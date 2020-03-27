## Bootstrap Catalog Configuration

At the beginning of a project, you will always have to set up the core of the solution - the catalog itself. The concept of reusability that produces tremendous advantages for large enterprise solutions has associated costs as well - one should configure a fairly large number of diverse catalog building blocks that will be further used for catalog definitions. This includes:
1. Object types and layouts
2. Picklist definitions
3. Attributes definitions
4. Pricing elements definitions
5. And more

It does take a lot of precious time and effectively pulls the team from the "valuable" part of the catalog. One of `EPC on Steroids` purposes is exactly to minimize such configuration activities and focus on what matters - catalog design principles rather than mechanical configuration.

With `EPC on Steroids` one can:
1. Define baseline (core) components in the spreadsheet
2. Bulk-convert the definitions to Vlocity EPC configuration

Even more, the same baseline definitions from the spreadsheet can be load different Salesforce organizations, so that you can bootstrap your catalog configuration in literally minutes. In context like pre-sales or implementation projects with aggressive timelines this may become a life-saver capability. This also helps to promote catalog artifacts re-usability (and thus configuration consistency across an enterprise)

Watch ####### THIS ####### video that demonstates basline configuration setup within minutes.

## Facilitate Catalog Configuration for New Portfolios (or Changes)

Now, let's assume you already have a baseline catalog configuration and, maybe, even some product portfolio already configured. Now your goals is to either introduce a new portfolio (e.g. a mobile post-paid portfolio in addition to a fixed line portfolio). Or you want to make a change to a large number of offers or other artifacts (e.g. increase price for all offerings by 1 Euro; or attach a new characteristics to all products in a portfolio).

Since `EPC on Steroids` is essencially a "smart" spreadsheet, you can use all the powers of spreadsheet processors to make typical mass changes with a breeze. Copy-pasting configuration definitions in the spreadsheet are automatically translated into Vlocity artifacts configurations. A couple of clicks and the changes are done.

Typical business scenarios would be:
1. Introduce a new "flavor" of offerings within a portfolio (e.g. adding "Platinum" flavor to your metallic potfolio)
2. Introduce a new portfolio from scratch
3. Manipulating with characteristic behavior (e.g. hiding a characteristic on all offerings)
4. Bulk-price change
5. And many more

Watch ####### THIS ####### video that demonstates adding a `Platinum` phone number to the catalog configuration.

## Sharing Catalog COnfigurations Between Projects

Developing product models from scratch takes time. This includes understanding of a product portfolio, designing the model to fit into the catalog and, finally, configuring it in the system. Not only the team requires system configuration skills but also product modeling skills (accompanied with certain understanding of industry-specific modeling approaches and framework). To summarize, quite a lot of resources and skills have to be invested to craft a good product model. A simple model (residential Internet access) can take some 20 days of effort, while more complex networking products for businesses can require 50 days of work and more.

Imagine how awesome would it be to describe a model once and then be able to replicate it on different projects woth ease. Using such reference models not only save time. What is even more important is that these models require less mastery in product modeling from the adopting party (other projects, customers, partners, consultants). Starting from a baseline makes a huge qualittive difference.

With `EPC on Steroids` one can define a reference model design (the spreadsheet) and implementation (configured catalog artifacts). Distribution (sharing) these models can be done either in a form of a datapack (packaged configuration from a Salesforce organization) or the catalog spreadsheet.




## What If EPC on Steroids Does Not Support My Case

The `EPC on Steroids` supports core catalog configuration entities, including picklists, characteristics, objects types, products, etc. The primary focus is on helping you to tackle "massive" elements that consume a lot of time to create and maintain. On the other side, there are configuration elements that are fairly small in numbers (and, perhaps, complex from configuration process). Such items are intentionally left non-automated as time savings won't be significant. You can always configure such construct using standard Vlocity Product Console capabilities (as if EPC on Steroid does not exist).

To summarize, each catalog configuration artifacts is put into one of the categories and a corresponding support approach is used:

1. Large numbers, simple config > Automate in EOS, now > picklist, characteristics > products, etc.
2. Large numbers, complex config > Automate in EOS, roadmap > promotions, etc.
3. Small numbersm simple config > Automate in EOS, roadmap, prio 2 > context dimensions, facets, etc.
4. Small numbers, complex config > Configure manually

The important thing is that with `EPC on Steroids` you `save time` where it makes sense, while being able to deliver complete solutions by enriching configuration manually (where the tools provides limited capabilities). Remember that the `EPC on Steroids` is not a replacement to Vlocity Product Console but rather a design and configuration catalyst.