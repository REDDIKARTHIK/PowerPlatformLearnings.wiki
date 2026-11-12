Two model-driven apps can share a Dataverse table and still need different records to appear in Global Search. For example, a customer-facing app might need to omit supplier accounts while another app searches the same Account table normally. Can you apply that distinction automatically and keep the native search bar?

In a development proof of concept, two independent methods installed the same browser-side filter successfully. The detail that made the difference was **which window owned the search request**.

## Why views and facets fall short

An Account view can filter rows in its own grid. Its filter does not automatically apply to Global Search in the app. Quick Find configuration is shared at the table level, and search facets require the user to choose a filter. The requirement here is automatic, app-specific filtering of rows in a shared table. [Microsoft Learn: Configure Dataverse search](https://learn.microsoft.com/en-us/power-platform/admin/configure-relevance-search-organization)

## What the browser showed

In the tested client, the native search bar sent `POST /api/search/v1.0/query` using `fetch(Request)`. The app ID was available as the `appid` parameter in the top-level page URL. The request payload contained the searched entities and, when a facet was selected, a filter. [Microsoft Learn: Dataverse search v1.0](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/search/legacy)

The first ribbon test wrapped `window.fetch`. The search request still went through untouched because Global Search called fetch from the top-level app shell. Wrapping `window.top.fetch` fixed the interception in Dev. The installer uses the top window's `Request` constructor when handling request objects and a guard on the top window so repeat invocations do not stack wrappers.

## Two ways to install the filter

| Approach | Trigger verified in Dev |
| --- | --- |
| **App load** | App-load configuration in `customizations.xml` calls the JavaScript installer during application loading. |
| **Application Ribbon Enable Rule** | An Application Ribbon command references an Enable Rule whose `CustomRule` calls the installer when the platform evaluates the command. |

Either approach can invoke the installer independently. The XML below illustrates the ribbon approach with an example web resource name. The JavaScript entry point used by the rule must return an enablement result. Rule timing can vary because the rule evaluates command availability. [Microsoft Learn: Define ribbon enable rules](https://learn.microsoft.com/en-us/power-apps/developer/model-driven-apps/define-ribbon-enable-rules)

```xml
<CustomRule FunctionName="installGlobalSearchFilter"
            Library="$webresource:example_/js/globalSearchFilter.js" />
```

## Scope the filter to the Account table

Check the current app ID and match the search request before rewriting its JSON body. Apply the Account clause when the request searches all tables (Top results) or includes Account. Pass through searches from other apps and requests that target only other tables, such as Contacts or Leads.

For example, an Account choice column could exclude two categories using this clause. The column name and numbers below are illustrative. Use the logical column name and choice values from your environment.

```text
account:(example_category ne 100000001 and example_category ne 100000002)
```

The grouping matters. In the console tests, an ungrouped exclusion suppressed Contact and Lead matches in Top results when no Account matched. Putting both exclusions inside one `account:(...)` clause preserved those results. When an Account facet is already present, merge its predicate into that same Account group. Preserve the facet's Boolean grouping and any filters scoped to other tables.

## What to verify in your environment

- Test each installation approach independently on a fresh app launch and when opening a direct search link. Confirm the wrapper runs before the first query.
- Compare Top results, Account-only results, and Contact- or Lead-only results. Include a search term that matches a Contact or Lead and no Accounts.
- Switch between apps without a full reload and confirm the filter only applies in the intended app.
- Test multiple facets, OR conditions, blank choice values, paging, suggestions, and autocomplete. Inspect actual endpoint versions and request bodies in the browser's Network panel.

## Support and security boundaries

**This is an unsupported customization.** Ribbon rules can call JavaScript, but the fetch override depends on the app shell's internal request and frame behavior. A platform update, request parsing failure, or late installer can cause search to continue without the filter. [Microsoft Learn: Supported model-driven app customizations](https://learn.microsoft.com/en-us/power-apps/developer/model-driven-apps/supported-customizations)

**This changes search visibility in the browser only.** Dataverse permissions still govern access. A user with read access can retrieve the excluded records through other views, direct URLs, APIs, and experiences outside the patched search flow. Use Dataverse permissions when the requirement is to enforce access. [Microsoft Learn: Search for records in model-driven apps](https://learn.microsoft.com/en-us/power-apps/user/relevance-search)
