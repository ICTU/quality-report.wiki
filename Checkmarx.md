HQ can use the Checkmarx API to read the number of security warnings from Checkmarx. 

To use it, create a Checkmarx instance:

    CHECKMARX = metric_source.Checkmarx()

And add it to the project:

    PROJECT = Project(
        ...
        metric_sources={Checkmarx: CHECKMARX})

Finally, you need to tell HQ how to find the right analysis for each of the applications or components that are analyse by Checkmarx:

    APPLICATION = Application(
        ...
        metric_source_ids={
            CHECKMARX: "<project id>")

If you upload code manually to Checkmarx (instead of Checkmarx checking a source code repository for changes itself) you want to set the `manual_code_upload` option so HQ ignorse the scan attempts of Checkmarx for determining the date of the last scan:

    CHECKMARX = metric_source.Checkmarx(manual_code_upload=False)

 