TL;DR - Create a policy for getting stuff into your repository, applying some QA and standards, and then describe your policy for keeping that stuff around.

In week 6 we created a deposit policy that specified what kind of data our repository would accept, from whom we would accept data, and the size and formats we preferred for deposit. This included not only what you would accept, but also what guarantees you would offer to depositors, and how often you would revisit the relevance of their data for your repository to continue meeting its goals (operating under budget constraints).

In this activity, we are going to think about what we do with deposits. That is, how do we decide what actions we should take once we've established that a data collection is relevant to our repository. This includes a workflow for ingesting, transforming, and applying a license to this data.

The basis for each policy are described below. These are the basic requirements for your final deliverable:

Ingest

How will users upload data to your repository? What kind of authenticity checks would you perform to make sure this data is what it purports to be? Does this include any virus scanning tools? (hint: CKAN provides some easy answers to this)

Our repository will partner only with respected institutions who will provide the NetCDF files, as such our organization will be less focused on authenticity checks given the respected nature of our partners.

How will you provide a receipt to users? What kind of information should this receipt include?

We will contact the users with a link to the uploaded repository for them to see. Additionally the receipt will include timestamps, the data uploaded and any relevant licensing information related to our repository.

How will you identify confidential / private information contained in this data? What is your policy for removing / redacting / protecting this kind of content?

Any data that is given to us by our government affiliated partners will not be confidential in nature and will not have any data needing to be redacted. In the event confidential data is mistakenly sent to our repository we will comply with our partners takedown requests.

How will you apply an identifier to each data collection? What kind? Why?

In the metadata files for the document, we will provide the original file's hash value in addition to a unique identifier indicating the n'th file we have recieved (i.e. 10,000th file thats been submitted).

What additional metadata (beyond what the depositor provides) should be created?

xxxx

Is there any additional documentation required to use this data?

Given the non-technical nature of our intended stakeholders, an accompanying document will be provided explaining the intricacies of the .csv including column definitions and brief description of how to interpret meteorological data


Transformation

What steps should be taken to normalize the data? (hint: You could go through something like common transforms in Refine and come up with an easy (and exhaustive) template)
This should include things like: Consistent column (variable) names, standardizing missing or null values, labeling values (by type - e.g. text, number, boolean),

Standardize the values across rows
separate non-normalized columns
handle NULL values vs. 0
standardize data types (True/False)

What format should the data be stored as? Does this differ from how it should be served to end-users?

CSV file for ease of use
Original NetCDF files are large in storage, thus when storing the files on our server, they will be in .CSV format. However in most cases a duplicate copy of the original NetCDF file will be maintained.

How will you record, store, and provide end-users information about what changes you've made to a dataset? (e.g. When you migrate file formats, or update the data you could then change the version of the dataset from 1.0 to 2.0? Conversely, you could have an "updated_last" field in your metadata, etc.)
Licenses

Including a metadata field that documents most recent changes would inform our users of the file lifecycle and any relevant changes that have been made.

What licenses will you attach to a dataset, and why?

open source license -- that allows for modification

Will you make any exceptions?

given the nature of open source license, we will not need to make any exceptions. Our repository will not except data that is under a proprietary license.