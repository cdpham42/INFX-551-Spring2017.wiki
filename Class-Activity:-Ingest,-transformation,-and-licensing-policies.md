TL;DR - Create a policy for getting stuff into your repository, applying some QA and standards, and then describe your policy for keeping that stuff around.

In week 6 we created a deposit policy that specified what kind of data our repository would accept, from whom we would accept data, and the size and formats we preferred for deposit. This included not only what you would accept, but also what guarantees you would offer to depositors, and how often you would revisit the relevance of their data for your repository to continue meeting its goals (operating under budget constraints).

In this activity, we are going to think about what we do with deposits. That is, how do we decide what actions we should take once we've established that a data collection is relevant to our repository. This includes a workflow for ingesting, transforming, and applying a license to this data.

The basis for each policy are described below. These are the basic requirements for your final deliverable:

Ingest

How will users upload data to your repository? What kind of authenticity checks would you perform to make sure this data is what it purports to be? Does this include any virus scanning tools? (hint: CKAN provides some easy answers to this)
How will you provide a receipt to users? What kind of information should this receipt include?
How will you identify confidential / private information contained in this data? What is your policy for removing / redacting / protecting this kind of content?
How will you apply an identifier to each data collection? What kind? Why?
What additional metadata (beyond what the depositor provides) should be created?
Is there any additional documentation required to use this data?
Transformation

What steps should be taken to normalize the data? (hint: You could go through something like common transforms in Refine and come up with an easy (and exhaustive) template)
This should include things like: Consistent column (variable) names, standardizing missing or null values, labeling values (by type - e.g. text, number, boolean),
What format should the data be stored as? Does this differ from how it should be served to end-users?
How will you record, store, and provide end-users information about what changes you've made to a dataset? (e.g. When you migrate file formats, or update the data you could then change the version of the dataset from 1.0 to 2.0? Conversely, you could have an "updated_last" field in your metadata, etc.)
Licenses

What licenses will you attach to a dataset, and why?
Will you make any exceptions?