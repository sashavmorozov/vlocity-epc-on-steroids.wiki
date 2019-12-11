>
>   * [Q1. Why my products show "Attempt to de-reference null" error in Vlocity Product Console?](#q1-why-my-products-show-attempt-to-de-reference-null-error-in-vlocity-product-console)
>

#### Q1. Why my products show "Attempt to de-reference null" error in Vlocity Product Console?
If you try to view a product record created by the _EOS_ and it says "Attempt to de-reference null", then it likely comes from a not-fully-configure object type. If an object type does not have a configured _layout_, that typically leads to that large red banner in Vlocity Product Console.

<kbd><img src="https://user-images.githubusercontent.com/46906391/70662511-421e3180-1c5e-11ea-8b88-171df7dde299.png" width=512px/><kbd>


You can either configure the layout manually (nobody likes this option) or regenerate a layout for your object type from the _EOS_ user interface. But first, you need to take [this](https://github.com/sashavmorozov/vlocity-utilities/blob/master/salesforce_sfdx/main/default/classes/OtterEPCUtils.cls) and [this](https://github.com/sashavmorozov/vlocity-utilities/blob/master/salesforce_sfdx/main/default/classes/OtterEPCUtilsService.cls) classes and deploy them to your org (there is an ongoing work to have these artifacts included automatically). You can even deploy them with Vlocity DX from [this repository](https://github.com/sashavmorozov/vlocity-utilities).

Once done:
1. Return to the _EOS_ user interface (the spreadsheet)
2. Navigate to the `Object Types` tab
3. Check the object types to regenerate layouts for 
4. From the taskbar, choose _Catalog Scripts_ > _EPC Jobs_ > _Regenerate Object Types Layouts_  

This is somewhat a time-consuming operation (executed asynchronously), so allow some time to see results in the Vlocity  Product Console