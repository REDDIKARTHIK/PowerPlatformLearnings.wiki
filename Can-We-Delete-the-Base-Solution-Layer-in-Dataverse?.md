<html>
<body>
<!--StartFragment--><h1><span>Can We Delete the Base Solution Layer in Dataverse?</span></h1><p><em><span>A practical investigation into managed solution layers, publisher ownership, and an unexpected unmanaged layer.</span></em></p><p><span>When cleaning up a Dataverse environment, a common question is: </span><strong><span>Can we remove an older solution while keeping the solutions installed above it?</span></strong></p><p><span>I tested this using a custom table named </span><strong><span>ALM LAYER</span></strong><span> and a column named </span><strong><span>ALM Layer2</span></strong><span>. The investigation covered removing a middle solution and removing the original base solution when another solution used the same publisher.</span></p><p><span>The useful distinction is between removing a solution's contribution to a component and deleting the component itself. Those outcomes are not interchangeable.</span></p><h2><span>The test setup</span></h2><p><span>The initial screenshot showed three solutions contributing layers to the same column:</span></p>
Position | Solution | Publisher
-- | -- | --
Top | Solution C | Publisher C
Middle | Solution B | Publisher B
Base | Solution A | Publisher A

<p><strong><span>Scope of this explanation:</span></strong><span> The first arrangement and resulting unmanaged layer are shown in the screenshots. The explanation of how the values were preserved and the second arrangement reflect my interpretation supplied with the test. The cited Microsoft documentation supports same-publisher base replacement, but does not establish this unmanaged-layer mechanism as a universal rule. Existing unmanaged customizations or other component behavior must be considered separately.</span></p><h2><span>Practical verdict</span></h2><p><span>The defensible conclusion from these tests is:</span></p><blockquote><p><span>A middle managed layer can be removed while the shared component remains. The original base layer can also be removed in a supported same-publisher replacement scenario. Neither observation guarantees that every solution can be uninstalled, and the unmanaged-layer behavior described here should be understood in the context of the tested layer order.</span></p></blockquote><p><span>Before applying this to a real cleanup, inspect the layers and dependencies for all affected components. Record the effective configuration before and after the operation, and distinguish a successful solution uninstall from preservation of the behavior you intended to keep.</span></p><p><span>The key lesson is to evaluate </span><strong><span>layer position, publisher ownership, and component dependencies together</span></strong><span>. “Never delete the base” is too restrictive, while “any layer can be deleted” is too broad.</span></p><h2><span>References</span></h2><ol start="1"><li><p><a href="https://learn.microsoft.com/en-us/power-platform/alm/removing-dependencies"><span>Microsoft Learn: Removing dependencies overview</span></a></p></li><li><p><a href="https://learn.microsoft.com/en-us/troubleshoot/power-platform/dataverse/working-with-solutions/multiple-publisher-shared-component-failure"><span>Microsoft Learn: Solution upgrade or deletion fails when a shared component has multiple publishers</span></a></p></li></ol><div><hr></div><p><em><span>Evidence note: The layer tables reproduce the supplied screenshots and the reported middle-solution deletion. The precedence explanation incorporates the test author's clarification. Exact property values and the comparison arrangement were not independently reproduced for this article.</span></em></p><p></p><!--EndFragment-->
</body>
</html># Can We Delete the Base Solution Layer in Dataverse?

*A practical investigation into managed solution layers, publisher ownership, and an unexpected unmanaged layer.*

When cleaning up a Dataverse environment, a common question is: **Can we remove an older solution while keeping the solutions installed above it?**

I tested this using a custom table named **ALM LAYER** and a column named **ALM Layer2**. The investigation covered removing a middle solution and removing the original base solution when another solution used the same publisher.

The useful distinction is between removing a solution's contribution to a component and deleting the component itself. Those outcomes are not interchangeable.

## The test setup

The initial screenshot showed three solutions contributing layers to the same column:

| Position | Solution | Publisher |
| --- | --- | --- |
| Top | Solution C | Publisher C |
| Middle | Solution B | Publisher B |
| Base | Solution A | Publisher A |

Throughout this article, **base** means the lowest managed layer for this custom component in the test, not the platform's system solution. A solution can occupy different positions for different components, so inspecting one column does not describe every component in that solution.

## Test 1: Removing the middle solution

I removed **Solution B**, leaving **Solution A and Solution C**.

| Before, top to bottom | After, top to bottom |
| --- | --- |
| Solution C — Publisher C | Solution C — Publisher C |
| Solution B — Publisher B | Solution A — Publisher A |
| Solution A — Publisher A | — |

This test demonstrated that an intervening managed layer could be removed while the shared column remained. We did not need to remove Solution C simply because it sat above Solution B.

Microsoft's dependency documentation describes this distinction: removing a non-base layer can remove only that layer, while removing the sole layer deletes the component. A successful operation on one shared column does not guarantee that an entire solution can be uninstalled; other components may have blocking dependencies. [1]

## Test 2: Another solution with the same publisher

In the second captured configuration, **Solution A2** used **Publisher A**, matching the original base solution's publisher.

| Position before removing Solution A | Solution | Publisher |
| --- | --- | --- |
| Top | Solution A2 | Publisher A |
| Middle | Solution C | Publisher C |
| Base | Solution A | Publisher A |

The important relationship was between **Solution A and Solution A2**. Their names were not what mattered; they shared the component owner's publisher.

After the base-removal test, the screenshot showed:

| Position | Layer | Publisher |
| --- | --- | --- |
| Top, active | Unmanaged layer | Environment default publisher |
| Middle | Solution C | Publisher C |
| Base | Solution A2 | Publisher A |

Solution A was absent, and Solution A2 appeared at the bottom of the remaining managed stack.

Microsoft explicitly documents a scenario in which another layer from the same publisher replaces the original base layer when its solution is uninstalled. This supports the central finding: **the original base solution is not always permanently required.** [1]

## Why the publisher matters

Component ownership is associated with the publisher of the base layer. Removing a base layer cannot simply transfer ownership to a different publisher. Microsoft's troubleshooting guidance describes failures when base-layer removal would change that publisher. [2]

For this reason, a stack containing only Solution A from Publisher A and Solution C from Publisher C is materially different from the tested stack that also includes Solution A2 from Publisher A.

However, a matching publisher should not be treated as a universal uninstall guarantee. The full component stack and the other components affected by the operation still need examination.

## Why did an unmanaged layer remain above Solution C?

The explanation from my test is about preserving the effective changes when the component's base ownership moves to Solution A2.

Before deleting Solution A, the order was **A -> C -> A2**, from bottom to top. A2's changes sat above C. After deleting A, A2 became the base managed layer, below C.

Simply placing all of A2's effective changes at the base would put them underneath C. For a property modified by both solutions, that could change which value takes precedence. My interpretation of the observed result is that the additional effective changes from A2 were retained at the top as an **active unmanaged layer**, while A2 supplied the replacement managed base.

| Position | Before removing A | After removing A |
| --- | --- | --- |
| Top | A2 - its changes are above C | Active unmanaged layer - interpreted as preserving A2's effective changes |
| Middle | C | C |
| Base | A | A2 |

The distinction is important: **Solution A2 did not become an unmanaged solution.** Its managed layer remained as the base; the separate active layer preserved the changes described in this test interpretation.

For illustration, suppose A2 and C both changed the same property. Before removal, A2's value was above C's. Moving A2 below C without retaining that effective value above C could reverse the result. This example explains the precedence issue; the actual property values were not captured in the supplied screenshots.

## Why A -> A2 -> B is different

Now consider the order **A -> A2 -> B**, from bottom to top, where A and A2 share a publisher and B is the upper solution.

Here, A2 is already below B. When A is removed and A2 becomes the base, A2 remains below B. There is no reversal of the relative order between A2 and B.

Under the same explanation, no additional unmanaged layer is needed merely to preserve A2's position relative to B: the upper solution's changes were already above A2 and remain above it.

| Arrangement, bottom to top | Effect of making A2 the base | Result described by this explanation |
| --- | --- | --- |
| A -> C -> A2 | A2 moves from above C to below C | A2's effective changes are retained above C in an active unmanaged layer |
| A -> A2 -> B | A2 remains below B | No new unmanaged layer is needed for this precedence reason |

**Scope of this explanation:** The first arrangement and resulting unmanaged layer are shown in the screenshots. The explanation of how the values were preserved and the second arrangement reflect my interpretation supplied with the test. The cited Microsoft documentation supports same-publisher base replacement, but does not establish this unmanaged-layer mechanism as a universal rule. Existing unmanaged customizations or other component behavior must be considered separately.

## Practical verdict

The defensible conclusion from these tests is:

> A middle managed layer can be removed while the shared component remains. The original base layer can also be removed in a supported same-publisher replacement scenario. Neither observation guarantees that every solution can be uninstalled, and the unmanaged-layer behavior described here should be understood in the context of the tested layer order.

Before applying this to a real cleanup, inspect the layers and dependencies for all affected components. Record the effective configuration before and after the operation, and distinguish a successful solution uninstall from preservation of the behavior you intended to keep.

The key lesson is to evaluate **layer position, publisher ownership, and component dependencies together**. “Never delete the base” is too restrictive, while “any layer can be deleted” is too broad.

## References

1. [[Microsoft Learn: Removing dependencies overview](https://learn.microsoft.com/en-us/power-platform/alm/removing-dependencies)](https://learn.microsoft.com/en-us/power-platform/alm/removing-dependencies)
2. [[Microsoft Learn: Solution upgrade or deletion fails when a shared component has multiple publishers](https://learn.microsoft.com/en-us/troubleshoot/power-platform/dataverse/working-with-solutions/multiple-publisher-shared-component-failure)](https://learn.microsoft.com/en-us/troubleshoot/power-platform/dataverse/working-with-solutions/multiple-publisher-shared-component-failure)

---

*Evidence note: The layer tables reproduce the supplied screenshots and the reported middle-solution deletion. The precedence explanation incorporates the test author's clarification. Exact property values and the comparison arrangement were not independently reproduced for this article.*