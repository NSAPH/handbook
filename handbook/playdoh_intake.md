# Data Intake Form

The `data/play-doh/` folder in the lab share is an unstructured data repository housing datasets that do not conform to the [LEGO](lego_data_model.md) standards. This space primarily stores data that has been imported into NSAPH data folders by NSAPH members. This page describes how to fill out the [data intake form](https://docs.google.com/forms/d/e/1FAIpQLSepkUF7_huaMQ_30tsCHOXjuSU2sf9zB9WcIGgO9QRy5Pw3mQ/viewform?usp=publish-editor) to import data into NSAPH data folders.

Data can only be imported into NSAPH data folders if it is documented with metadata and, with appropriate exceptions, shared with the NSAPH research community. This supports data security and the FAIR principles (Findable, Accessible, Interoperable, Reusable). Imported data is cataloged in the Play-Doh catalog and, when applicable, stored in `data/play-doh/`.

> ⚠️ **All import requests must go through the [data intake form](https://docs.google.com/forms/d/e/1FAIpQLSepkUF7_huaMQ_30tsCHOXjuSU2sf9zB9WcIGgO9QRy5Pw3mQ/viewform?usp=publish-editor).**
>
> If you need help filling it out, please reach out to a member of the Data Team via Basecamp.

## Definitions

* **Author:** the person or organization that created the dataset. If you have transformed another dataset in any way, you are considered the author of the derived dataset.
* **Depositor:** the person requesting to import a dataset into NSAPH data folders.
* **Data Team member:** a member of the NSAPH Data Team who helps the depositor get access to the data in NSAPH project folders.
* **Publicly accessible:** the data, or the code and source data to produce it, is available on a publicly accessible website, regardless of whether it has a DOI.

## Filling out the Form
### Decision Tree

Answer the questions in the decision tree below to find your outcome. The [intake form](https://docs.google.com/forms/d/e/1FAIpQLSepkUF7_huaMQ_30tsCHOXjuSU2sf9zB9WcIGgO9QRy5Pw3mQ/viewform?usp=publish-editor) asks the same questions in the same order. Your outcome determines whether you need to create a Harvard Dataverse entry (and get a DOI), where your data will be stored, and what other NSAPH members can see in the Play-Doh catalog.

![Play-Doh data intake decision tree](imgs/playdoh_decision_tree.png)

## Data Import Steps

**Step 1** Follow the decision tree above to find the outcome that applies to your dataset.

**Step 2** If the decision tree indicates that you should create a [Harvard Dataverse](https://dataverse.harvard.edu) entry (or encourages you to and you choose to), create it in the NSAPH subcollection of the [CAFE Dataverse](https://dataverse.harvard.edu/dataverse/cafe) following the [CAFE data management guidelines](https://climate-cafe.github.io/intro.html). If it indicates that you should contribute to CAFE extracted datasets, create an entry in the [CAFE Extracted Data Contributions](https://dataverse.harvard.edu/dataverse.xhtml?alias=cafe-extracted-data) collection instead. Extracted datasets are reposted exactly as downloaded, with the source's creator as the author and you as the depositor.

If the decision tree keeps your data in your project folder, the [intake form](https://docs.google.com/forms/d/e/1FAIpQLSepkUF7_huaMQ_30tsCHOXjuSU2sf9zB9WcIGgO9QRy5Pw3mQ/viewform?usp=publish-editor) will ask for the folder's path under `research_projects/`. Before submitting the form, grant the Data Team write access to that directory, or ask the Data Team for help.

NOTE: Submitting your Dataverse draft for publication gives you a DOI, which you enter in the [intake form](https://docs.google.com/forms/d/e/1FAIpQLSepkUF7_huaMQ_30tsCHOXjuSU2sf9zB9WcIGgO9QRy5Pw3mQ/viewform?usp=publish-editor). The CAFE team then reviews the submission (typically 1–2 weeks). You don't need to wait for CAFE approval to complete the intake form, but you do need to submit the draft and obtain the DOI first.

**Step 3** Using Globus, create a subfolder named with your username (for example, `jharvard`) within the `/import/` directory and transfer the data that needs to be imported into this folder. See the Globus user guide at ReD Sharepoint site > Documents > ReD-File Transfers with Globus.

NOTE: If you are using Globus for the first time, please notify either [Shreya Nalluri](mailto:snalluri@hsph.harvard.edu) and/or [Mahima Kaur](mailto:mahimakaur@hsph.harvard.edu) with your Globus ID so you can be added to the NSAPH collection.

**Step 4** Once the data transfer is complete, fill out and submit the [data intake form](https://docs.google.com/forms/d/e/1FAIpQLSepkUF7_huaMQ_30tsCHOXjuSU2sf9zB9WcIGgO9QRy5Pw3mQ/viewform?usp=publish-editor) so the data team can proceed with the importation process. Besides the decision tree questions, the form asks for your contact details, your PI, your institutional affiliation, and a link to your Basecamp project card; metadata describing the dataset (title, summary, DOI or N/A, spatial and temporal coverage and resolution, domain, keywords, an optional code repository, and the motivation, funding, and people involved); and the import path where you staged the data in Globus. If the decision tree keeps your data in your project folder, it also asks for the folder's path, confirmation that the Data Team has write access, and, if others can access the data with permission, how to request access.

>**What Happens After Submission?**
>The data team will:
>* Review the Dataverse entry (if applicable) and associated metadata, and confirm that the dataset meets applicable data standards and Play-Doh requirements.
>* Move the data to its final location: the `data/play-doh/` directory, or your project folder if the decision tree keeps the data there.
>* Add the dataset to the [Play-Doh catalog](https://docs.google.com/spreadsheets/d/1IPhl_-Zgn6EkWPpUkARkzNNW82RZDArxXJ98XPpm4JQ/edit?resourcekey=&gid=615500760#gid=615500760) with the visibility set by your decision tree outcome and update the data location in the intake form accordingly.
>* Get back to you with an update on the status of your import.