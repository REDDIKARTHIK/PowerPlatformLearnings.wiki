🚀 𝐘𝐨𝐮𝐫 𝐏𝐨𝐰𝐞𝐫 𝐏𝐥𝐚𝐭𝐟𝐨𝐫𝐦 𝐚𝐩𝐩 𝐢𝐬 𝐫𝐞𝐚𝐝𝐲… 𝐛𝐮𝐭 𝐢𝐬 𝐢𝐭 𝐫𝐞𝐚𝐥𝐥𝐲 𝐫𝐞𝐚𝐝𝐲 𝐟𝐨𝐫 𝐀𝐩𝐩𝐒𝐨𝐮𝐫𝐜𝐞?

After sharing that my Internal Sales CRM was successfully published on Microsoft AppSource, I received quite a few messages asking:-

“How did you package the solution?”
“How did you create the AppSource package?”
“What about Azure Blob Storage and SAS URL?”
“How does Partner Center submission work?”
“What happens during Microsoft certification?”

So instead of answering everyone individually, I decided to put together a practical step-by-step publishing guide based on my own experience. 🙌I’ve covered the journey I went through to take the solution from:

Power Platform Solution → Managed Solution → Marketplace Package → Azure Blob Storage → Partner Center → Microsoft Certification → AppSource 

🚀The guide covers the key steps around:
🔹 Managed solution preparation
🔹 Package Deployer setup
🔹 Marketplace package creation
🔹 Input.xml configuration
🔹 Terms amp; logo requirements
🔹 Azure Blob Storage amp; SAS URL
🔹 Partner Center configuration
🔹 Microsoft certification
🔹 Common certification issues and fixes 

Publishing an app is a completely different experience from simply building one. 😄
Building the Internal Sales CRM was one part of the journey  getting it through the AppSource publishing and certification process taught me a whole new side of the Microsoft ecosystem.
Since I’ve now gone through the process myself, I wanted to document it so that other Dynamics 365 and Power Platform developers can use it when they decide to publish their own solutions.

📘 I’m sharing the publishing guide here for anyone who is planning to take their Power Platform solution to Microsoft AppSource.

If youre planning to publish your own app, save this post hopefully it saves you some time and a few certification headaches. 😄
And if you’ve already published an app on AppSource, I’d love to hear about your experience.What was the most challenging part for you  Packaging, Azure, Partner Center, or Certification? 👇
# Publishing a Power Platform App on Microsoft AppSource

**Author:** Karthik Reddi  
**Edition:** 1.0 | October 2026

A step-by-step guide to packaging a Dataverse solution, preparing a Marketplace listing, and completing the publishing process.

This guide covers the **Dynamics 365 apps on Dataverse and Power Apps** offer route. The examples use `YourApp` and `YourCompany`; replace them with your actual app and publisher details.

## Contents

- [1. Prerequisites](#1-prerequisites)
- [2. Export the managed solution](#2-export-the-managed-solution)
- [3. Create the Package Deployer project](#3-create-the-package-deployer-project)
- [4. Verify the Package Deployer output](#4-verify-the-package-deployer-output)
- [5. Create package.zip](#5-create-packagezip)
- [6. Create Input.xml](#6-create-inputxml)
- [7. Create TermsOfUse.html](#7-create-termsofusehtml)
- [8. Create the final Marketplace package](#8-create-the-final-marketplace-package)
- [9. Upload to Azure Blob Storage](#9-upload-to-azure-blob-storage)
- [10. Generate and test a read-only SAS URL](#10-generate-and-test-a-read-only-sas-url)
- [11. Configure Partner Center](#11-configure-partner-center)
- [12. Keep the two logo assets separate](#12-keep-the-two-logo-assets-separate)
- [13. Add the demo video URL](#13-add-the-demo-video-url)
- [14. Certification checklist](#14-certification-checklist)
- [15. Complete the publishing flow](#15-complete-the-publishing-flow)
- [Official documentation](#official-documentation)
- [Customize the examples](#customize-the-examples)

## Package overview

| Artifact | Contains | Used for |
| --- | --- | --- |
| `YourApp_1_0_0_0_managed.zip` | Exported managed solution | Input to Package Deployer |
| `package.zip` | Deployment assembly, asset folder, content types | Inner deployment package |
| `YourCompany_YourApp_1_0_0_0.zip` | Inner package, metadata, icon and license terms | Upload to Azure and reference in Partner Center |

> **Example values:** File names, dates, country codes, URLs and publisher names must match your release. Keep live SAS tokens and private reviewer credentials out of your public wiki.

## 1. Prerequisites

Have a working Power Platform solution; a managed solution ZIP; Power Platform CLI; the .NET SDK and any targeting tools required by your generated project; an Azure Storage account; and a Partner Center publisher account ready for Marketplace submissions.

Prepare your product logo, screenshots, Terms of Use, privacy information, product/demo video, website and support URL. Keep a separate Dataverse environment available for installation testing. Record the app version, dependencies, supported languages and intended markets.

## 2. Export the managed solution

In your development environment, open the solution, verify the components and dependencies, publish your changes, and export as Managed. Keep the original development solution and the exported release ZIP. Example filename:

```text
YourApp_1_0_0_0_managed.zip
```

## 3. Create the Package Deployer project

Open PowerShell in a working folder containing the exported ZIP. Check the CLI and SDK, create the package project, add the solution, then publish the project. [CLI commands][ref1], [Package Deployer][ref2]

```powershell
pac --version
dotnet --info
pac package init --outputDirectory DeploymentPackage
cd .\DeploymentPackage
pac package add-solution --path ..\YourApp_1_0_0_0_managed.zip
dotnet publish
```

Resolve build errors before packaging. Add any additional solutions in their required import order. Keep a record of the CLI version and build configuration used for each release.

## 4. Verify the Package Deployer output

Find the published output produced by your build. One possible output path is `bin/Debug/net472/pdpublish`; your framework and configuration may produce a different path. Inspect the output rather than assuming this exact directory exists.

```text
DeploymentPackage/
  bin/Debug/<target-framework>/pdpublish/
    DeploymentPackage.dll
    PkgAssets/
      ImportConfig.xml
      YourApp_1_0_0_0_managed.zip
      manifest.ppkg.json
      ...other required assets
```

Review ImportConfig.xml and the package customization code. Confirm the solution ZIP and required assets are included. Preserve the generated manifest name; current Microsoft examples use manifest.ppkg.json. Do not rename generated assets to match an older screenshot. [Microsoft documentation][ref2]

## 5. Create package.zip

Create a staging folder named PackageBuild. Copy the published assembly and its complete asset folder into it. Add [Content_Types].xml using the content-types example below. Select the contents of PackageBuild and compress them, so these entries appear directly at the ZIP root:

```text
package.zip
  [Content_Types].xml
  DeploymentPackage.dll
  PkgAssets/
    ImportConfig.xml
    YourApp_1_0_0_0_managed.zip
    manifest.ppkg.json
    ...other required assets
```

The asset folder name must match the project configuration. The package icon can also be included among project assets if needed; the Marketplace wrapper still needs its own referenced icon. Open the ZIP and check that no PackageBuild parent folder was added.

### Create [Content_Types].xml

Use Microsoft's content-types sample in reference [Microsoft documentation][ref3] as the authoritative starting point. The following compact example covers the extensions shown in this guide; extend it for additional packaged file types.

```xml
<?xml version="1.0" encoding="utf-8"?>
<Types
 xmlns="http://schemas.openxmlformats.org/package/2006/content-types">
  <Default Extension="xml" ContentType="application/octet-stream" />
  <Default Extension="dll" ContentType="application/octet-stream" />
  <Default Extension="zip" ContentType="application/octet-stream" />
  <Default Extension="json" ContentType="application/octet-stream" />
  <Default Extension="png" ContentType="application/octet-stream" />
  <Default Extension="jpg" ContentType="application/octet-stream" />
  <Default Extension="html" ContentType="application/octet-stream" />
</Types>
```

Save the filename exactly, including the square brackets. Check that your editor has not appended .txt. Keep one copy at the root of package.zip and another at the root of the final Marketplace ZIP.

### Keep the three ZIP files distinct

Managed solution ZIP: your exported application components. Inner package.zip: the Package Deployer assembly, assets and content-types file. Final Marketplace ZIP: the inner package plus listing package metadata, icon and terms.

Only the final Marketplace ZIP is uploaded as the package used by Partner Center. Give each release a unique filename and retain a copy of the exact submitted files.

## 6. Create Input.xml

Save this file beside package.zip in the final staging folder. The values below are examples, not your completed submission settings. Preserve element and attribute capitalization. [Microsoft documentation][ref3]

```xml
<?xml version="1.0" encoding="utf-8"?>
<PvsPackageData>
  <ProviderName>YourCompany</ProviderName>
  <PackageFile>package.zip</PackageFile>
  <SolutionAnchorName>YourApp_1_0_0_0_managed.zip</SolutionAnchorName>
  <StartDate>10/17/2026</StartDate>
  <EndDate>12/31/2030</EndDate>
  <SupportedCountries>US,IN</SupportedCountries>
  <LearnMoreLink>https://example.com/your-app</LearnMoreLink>
  <Locales>
    <PackageLocale Code="1033" IsDefault="true">
      <Logo>YourApp_32x32.png</Logo>
      <Terms>
        <PackageTerm File="TermsOfUse.html" />
      </Terms>
    </PackageLocale>
  </Locales>
</PvsPackageData>
```

Replace the provider, solution filename, dates, countries, website, logo and terms filename. Use MM/DD/YYYY dates. Country codes are comma-separated without spaces. The solution anchor must identify the actual packaged solution ZIP; keep its value on one line in your final file.

1033 represents US English. Match supported locale codes to the solution, and supply the corresponding terms and assets for each language. Confirm that every referenced file exists with matching spelling.

## 7. Create TermsOfUse.html

Create an HTML file containing the license terms that apply to your product. Include the following sections: introduction; authorized use; user responsibilities; data usage; intellectual property; third-party services; disclaimer; limitation of liability; termination; and contact information.

Use your own product, company and contact details. Ensure the text describes how the product actually operates and is consistent with the privacy information in your listing. This guide supplies the document structure, not a completed legal agreement.

## 8. Create the final Marketplace package

Stage the following five items together. Use the exact filenames referenced by Input.xml. Select the items inside the staging folder, compress them, and name the release ZIP using your company, app and version.

```text
YourCompany_YourApp_1_0_0_0.zip
  [Content_Types].xml
  Input.xml
  YourApp_32x32.png
  package.zip
  TermsOfUse.html
```

All five items belong directly at the outer ZIP root. Do not include an extra AppSourcePackage folder around them. For this single-language example, the inner package remains a ZIP file inside the outer ZIP.

### Inspect before upload

Open the outer archive and confirm its five entries. Open package.zip and check the assembly, content-types file and asset folder. Inspect the actual managed solution filename and compare it with SolutionAnchorName. Check both XML files for valid syntax.

## 9. Upload to Azure Blob Storage

In Azure, create or select your Storage account and a blob container for releases. Upload the final Marketplace ZIP. Keep the release filename consistent with your submission record.

```text
Azure Storage account
  Blob container
    YourCompany_YourApp_1_0_0_0.zip
```

Confirm that the uploaded object is the outer Marketplace package. Uploading only the managed solution or the inner package.zip leaves out required Marketplace metadata.

## 10. Generate and test a read-only SAS URL

Generate a blob SAS URL with read permission for the uploaded release. Use HTTPS and allow enough time for verification and publication. Microsoft recommends an expiry at least one month in the future. [Microsoft documentation][ref4]

```text
https://<account>.blob.core.windows.net/<container>/YourCompany_YourApp_1_0_0_0.zip?<read-only-SAS-token>
```

Test it in a private browser session and verify that it downloads the expected ZIP without an Azure sign-in. Paste that complete URL into the package location field in Partner Center.

Keep the live SAS token out of public documentation. If it expires or is replaced, update the package URL in the offer and repeat the download check. Network restrictions on the storage account must also allow Microsoft to retrieve the package.

## 11. Configure Partner Center

Create or open the appropriate Dynamics 365 apps on Dataverse and Power Apps offer. Complete offer information, product name and description, categories, industries, keywords, logos, screenshots, video, support information, privacy/legal information, the package URL and testing instructions.

In Technical configuration, set the applicable base license model, package location and package availability regions. Follow the current portal guidance for any additional configuration. Save your draft. [Microsoft documentation][ref4]

Write test instructions that let a reviewer reproduce installation and core functionality: prerequisites, setup sequence, access details where needed, sample data, expected results and support contact. Supply private access information through the submission channel, not in this public guide.

## 12. Keep the two logo assets separate

Package icon: supply a 32 x 32 PNG or JPG, referenced by the Logo element in Input.xml. Partner Center listing logo: provide a separate high-quality asset meeting the dimensions and file rules shown in the current portal.

Check image quality, correct dimensions, legible text, clean edges and appropriate use of trademarks. Use your own branding; use Microsoft branding only in accordance with its applicable guidelines.

## 13. Add the demo video URL

Use the full YouTube watch URL and test it while signed out. Show installation context and the product's main user journey. Confirm that the video is accessible to reviewers.

```text
https://www.youtube.com/watch?v=YOUR_VIDEO_ID
```

Using the full watch URL keeps the example consistent; shortened links are not necessarily rejected. Follow the current portal's supported video-host and URL requirements.

## 14. Certification checklist

- [ ] Managed solution exported with the correct version.
- [ ] Package Deployer build succeeds.
- [ ] package.zip created and inspected.
- [ ] Input.xml completed with matching file references.
- [ ] TermsOfUse.html created with product-specific terms.
- [ ] 32 x 32 package icon included.
- [ ] Final Marketplace ZIP created.
- [ ] Inner and outer ZIP root structures verified.
- [ ] Final package uploaded to Azure.
- [ ] Read-only SAS URL generated with sufficient validity.
- [ ] SAS download tested without an authenticated session.
- [ ] Partner Center listing completed.
- [ ] Marketplace logo quality and dimensions checked.
- [ ] Video URL checked.
- [ ] Screenshots added.
- [ ] Testing instructions supplied.

### Additional release checks

Install the package in a clean test environment with the stated prerequisites. Exercise the advertised features and inspect deployment logs. Verify dependencies, connection setup and environment-specific settings. For an update, test the upgrade path and retention of existing customer data.

## 15. Complete the publishing flow

Power Platform solution  >  Managed solution  >  Package Deployer  >  package.zip  >  Marketplace ZIP  >  Azure Blob Storage  >  SAS URL  >  Partner Center  >  Microsoft certification  >  AppSource.

Use the offer's review and publishing controls to submit the completed draft. Track validation and certification results, address reported issues, and resubmit when required. Verify the preview experience and complete any final go-live action requested by the portal. Confirm the public listing and installation after publication. [Microsoft documentation][ref5]

## Official documentation

1. [Power Platform CLI: package command group](https://learn.microsoft.com/en-us/power-platform/developer/cli/reference/package)

2. [Create packages for the Package Deployer tool](https://learn.microsoft.com/en-us/power-platform/alm/package-deployer-tool)

3. [Create a Marketplace package for your app](https://learn.microsoft.com/en-us/power-platform/developer/marketplace/create-package-app)

4. [Technical configuration for Dataverse and Power Apps offers](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/dynamics-365-customer-engage-technical-configuration)

5. [Review and publish an offer](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/review-publish-offer)

## Customize the examples

Replace YourCompany, YourApp, the solution version, example.com, the video ID, availability dates, countries and support details. Build paths depend on the installed tools and project configuration. Example XML and archive layouts must be checked against the actual generated package.


[ref1]: https://learn.microsoft.com/en-us/power-platform/developer/cli/reference/package
[ref2]: https://learn.microsoft.com/en-us/power-platform/alm/package-deployer-tool
[ref3]: https://learn.microsoft.com/en-us/power-platform/developer/marketplace/create-package-app
[ref4]: https://learn.microsoft.com/en-us/partner-center/marketplace-offers/dynamics-365-customer-engage-technical-configuration
[ref5]: https://learn.microsoft.com/en-us/partner-center/marketplace-offers/review-publish-offer
