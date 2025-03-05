
![4cc8ae87-7580-424d-a132-f5f192e3b2b3](https://github.com/SmartBenchSoftware/Documentation/assets/88866297/97bd0a06-fed1-44ba-ad6b-c5de903348af)

# About

Renaissance is a collection of automation tools for Onshape.
Save time and reduce errors with automation made easy.

[Try for free for 30 days.](https://appstore.onshape.com/apps/Utilities/NDYJQNNF4DWNBG4O6QLFTN4UIPRDQ2B7ABZSFXQ=/description)

###
# Assembly
***
### Assembly Export

Exporting all parts, drawings, flat patterns, or sub assemblies from a given assembly can be a difficult and time consuming process, prone to errors.
With the Renaissance Assembly Export Tool, this process is simplified into only a few clicks.

Start by selecting file formats to export.
Renaissance currently supports the following formats:
* Parasolid
* STEP
* IGES
* PDF
* DXF
If a file format you require is missing, please contact caden.armstrong@smartbenchsoftware.com to request additional formats.

Next, select all of the assembly components to export.
Clicking "Start Export" will begin the export process.
If "Export via Email" is selected, you will receive an email download link when the process is complete, otherwise the resulting zip file will be uploaded to the default workspace of the current document.

It is important to note that including sheet metal or drawings in the export will greatly impact the speed of the export. The best way to mitigate this issue is to have well organized documents. One part per document will reduce the time Renaissance spends looking for drawings.

Drawings export works by searching component documents for drawing tabs that contain views that reference the current part.
Renaissance matches both the part and the configuration of the part. If the assembly contains a configuration that is not represented in a drawing view, that drawing will not be exported.

Sheet metal flat patterns are only exported for sheet metal parts that have an Onshape generated flat pattern.
Flat patterns are exported from the TOP view.

Only Released items - this option will skip/ignore any selected components that are not released. The exact version and configuration needs to be released.

Ignore Standard Content - this option will skip/ignore any selected components that are Onshape Standard Content

Columns in the components table are filtered by search terms that are "Starts with". Search terms can be combined with a "+".
***
### Links

Assembly links will generate a CSV of all items in the current assembly including links to each one.
Links are formatted to include specific configurations of components.

File is delivered via browser download by default.
Selecting "Export Via Email" option will have the file emailed directly to the current user.

***
### Component Share

When designing an Onshape assembly using the methodology of one part per document, sharing an assembly and its components can be a difficult process. Sharing an assembly won't share all of the component documents, requiring a user to either put all the parts into a folder to share, or have to share all individual parts.
The Assembly Share Tool fixes this issue by allowing the user to share all component documents for a given assembly.

Start by entering the recipients email address and clicking "Add".
To remove an email from the list, click the garbage can icon left of the email.

Next, select the share permissions.
It is possible for the share action to fail if the combination of options is not supported, or if an invalid email is added.

Components are grouped by the document they belong to. If multiple components exist in the same document they will all be shared at once.
Select at least one document from the list and provide at least one email to share with.

Finally, clicking "Share Documents" will begin the sharing process.
Please note that with Onshape email notifications that sharing a large number of documents will result in a large number of notifications for the receiving user.

***
### Configured Properties

This application will generate rows in the configured properties table.
Start by selecting all of the configuration options to include in the generation of configuration rows.
Each possible combination of options is included in the resulting table.

When run, the application creates rows by setting the name of the part for that configuration.
The name will be the current name + a sequential number.
Any rows that already exist in the configured properties table will have the name property replaced.

Once complete, you will receive an email notification.

***
### Assembly Mirror

This application copies assembly instances and inserts them at a mirrored position.
As the parts themselves cannot be physically mirrored, there is two different options for mirroring the placement.

**Mirror Position** - This option takes the current position and mirrors it across the chosen plane. The rotation of the part is not affected.

**Rotation around normal** - This option will rotate the the part around the chosen plane's origin and normal by 180 degree. This produces a mirrored position and adjusted direction. For some symmetrical parts, this may be equivalent to a mirror.

Only top level parts and subassemblies can be chosen with this tool.
Sub-assembly parts need to be mirrored within their source sub-assembly.
If a sketch is chosen, it will be skipped.

***

# Part
***
### Bulk Config Export

Exporting all configurations of a part can be difficult for huge numbers of configurations.
This tool makes the process quick and easy by generating all possible combinations for you.

Start by opening a part studio containing configurations.

Select which file formats to export.
Renaissance currently supports:
* Parasolid
* STEP
* IGES

Next, select either the whole Part Studio, or a list of individual parts to export.
Exporting the whole part studio and selecting all parts are not the same.
Whole part studio will export the entire part studio as a single file, whereas selecting individual parts will export each part as their own file.

Next, Select which configuration options to include.
All rows from each table are selected by default.
For configuration variables, such as checkboxes, lengths, and angles, and specific value needs to be chosen.
For ranges of configuration values, Renaissance currently requires those to be made as a table.
Configurations that produce invalid geometry may be omitted from the export.

Renaissance will generate every possible combination of the configuration options.
Please note that this can result in a very large final export.

Clicking "Start Export" will begin this process. The user may close Renaissance while the process is working.
Exporting may take a few minutes upwards of a few hours depending on the number of files exported.
By default the resulting zip file will be uploaded to the current document default workspace.
The user may also selected to have the file download link emailed to them.

Filenames are generated via the user's settings.
To change the exported filenames, please go to the Setting tab in Renaissance to create a different schema, or to select Onshape Export rules.

***
### Configuration Value Export

The Onshape Variable feature has the option to measure values.
This tool provides the ability to export a CSV table containing the values of these variables across a range of configurations.

Start by selecting an export unit for length units.

Next, Select which configuration options to include.
All rows from each table are selected by default.
For configuration variables, such as checkboxes, lengths, and angles, and specific value needs to be chosen.
For ranges of configuration values, Renaissance currently requires those to be made as a table.
Configurations that produce invalid geometry may be omitted from the export.

Clicking "Start Export" will begin this process. The user may close Renaissance while the process is working.
Exporting may take a few minutes upwards of a few hours depending on the number of files exported.
By default the resulting CSV file will be uploaded to the current document default workspace.
The user may also selected to have the file download link emailed to them.

***
### Release Configured Items
Please note that this tool is currently in Beta as a manual step is required by the user to find the release draft ID.

This tool will add all configurations of a part to a release draft.

Start by creating a release draft.
Next, find the release draft by following these steps:
1. Open the release draft.
2. Click "View Audit Log" in the top right of the release draft.
3. A new tab containing a JSON file will open
4. Look for the line of text containing "objectId"
5. copy the value of the field after ObjectID
6. Paste into Renaissance

Next, select all of the parts to add to the release.
Currently, All of the possible combinations of configurations will be added.
Only named configurations (configuration tables) are supported.

Click "Add Items to Release Draft".

Please note that this process may take a few minutes.
Adding a very large number of items to a draft may cause performance issues in Onshape.

***
### Find and Replace
Find and replace allows for easy renaming of various elements in an Onshape document.
Start by selecting a scope: current tab or all tabs.
When all tabs is selected, only part studio contents will be modified, but all tab names will be updated.

Next, select which contexts to update. Find and replace current supports:
* Part Names
* Descriptions
* Part Numbers
* Feature Names
* Tab Names

Please note that Features with dynamic names (such as variables) are not supported.

Next, enter your search term under **find** and the replacement term under **Replace**.
The search term is case-sensitive. All occurrences of the term will be replaced.
A preview is visible under the **Replace** button.

Clicking **Replace** will begin the process. The user may close Renaissance while this is working.
The process may take a few minutes depending on the number of parts, features, tabs, etc.

***

### Remove Sketch Constraints

This application looks through the current feature tree and finds Sketch type features containing missing sketch constraints.
Missing sketch constraints are ones where a constraint has been added to the sketch, but the referenced entity is no longer valid. The constraint will appear red in the sketch editing UI, as well as shows the feature in red in the feature tree.

Select the Sketch features to remove constraints on, and click "Remove missing constraints" button.
The effected features will be edited to remove the constraints where the reference entity is missing.

Remove All Constraints will remove all constraints from a sketch instead of just missing or bad constraints.

***
### Image Cube

This application generates image of the 6 orthogonal directions of the current part studio.
Selecting the Option to use Configuration Table allows generating images of many configurations at once.
If the option is not selected, the current studio configuration is used.

The configuration table will generate all possible combinations of the given configuration table options.
Please note that a very large number of configurations is not supported, anything over 500 combinations will not generate.

Supported image option are:
* Show Edges
* Include Wire Bodies
* Include Surface Bodies
* Show All Parts - if selected, all parts will be included, otherwise only currently visible parts will be exported.

Images are 400x400 for each orientation, with the pixel size set such that the entire image is filled.

***
### Configured Properties

This application will generate rows in the configured properties table.
Start by selecting all of the configuration options to include in the generation of configuration rows.
Each possible combination of options is included in the resulting table.

When run, the application creates rows by setting the name of the part for that configuration.
The name will be the current name + a sequential number.
Any rows that already exist in the configured properties table will have the name property replaced.

Once complete, you will receive an email notification.

***
### Multiface DXF

This app allows the user to select multiple faces in a part studio and export as a single DXF.
This is useful in conjunction with the auto layout featurescript to allow exporting of nested shapes.

Once the app is open, select any number of planar faces.
Click Export to begin the process.

The first face chosen will determine the viewport of the export.
Selecting faces on multiple planes may result in errors or unexpected behavior.

Renaissance will return the DXF file as a browser download.

***
***
### Lock Configuration

This tool generates a new part studio with a derive feature set to reference the current part studio.
The configuration of the derive feature will be set to either the current configuration or multiple part studios will be created with each referencing a different configuration from a range of configurations selected by the user.

***
# Drawing
***
### Configured Drawings
The Configured Drawing tool allows the user to generate configured variations of the current drawing.

Start by creating a drawing containing view of a single configured part.

Next, select a combination of configurations to generate. Renaissance will generate every combination of selected configuration options. For each configuration selected, a duplicate drawing tab will be created, and each reference in the drawing will be updated with the new configuration. Only the configuration references will be updated, the drawing views may need to be moved, and drawing metadata updated. The process is equivalent to doing a right-click "update configuration" on each view in the drawing.

It is important to note that this will only work on drawings containing a single part studio reference.

***
# All Contexts
***
### Configuration Clone

The Configuration Clone tool will copy all of the configuration tables from one Part Studio or Assembly into the current tab.
This tool only works on Part Studios and Assemblies - Drawings are not supported.

Copy the full URL for the source tab containing at least one configuration parameter or table.
Insert the URL into Renaissance in the destination document, and click "Clone Configuration".
Renaissance will copy all of the tables and parameters into the current document.
Please note that Features will not be configured with this operation.

***
### Release Export

The Release Export tool allows for easy exporting of parts, assemblies, and drawings across multiple releases.

Start by selecting at least one item from any revision.

If any 3D files (such as parts or part studios) are included, you must select at least one File Type.

After the export is complete, the zip archive containing all selected files will be uploaded to the default workspace of this document.
If the "Export via email" option is selected, the zip file download link will be emailed to the current user.

***

### Publication Updater

This tool allows the user to quickly update items in a publication to either the latest version or latest revision (release).

Launch the tool from any context in a normal document (Part Studio, Assembly, drawing). Copy the URL of your publication and click "Load Publication".
The list of publication items will be shown. Select which items to update, and click either "Update to Latest Release" or "Update to Latest Version".

The option for latest release will go through the source document and find the version that is released that was most recently created.

Please note that this application does not actually update items. Items in a publication cannot be updated via the API. The application removes items and inserts them again with the correct URL. Links to specific items will no longer work and the user will be shown the "missing tab" message when the publication is loaded if the tab id is included in the URL. If a subset of tabs is updated, the order of the tabs will change.

***
### Link Tab

This tool lets you embed links to documents that are associated to tabs in Onshape.
Insert an embeddable link and click "Update" to view your page inside Renaissance.
The link is associated to the specific tab ID. This means that it is shared across Renaissance users with access to the Onshape document.

This tool supports creating an application tab for a full screen document that is not associated with any specific Part Studio, Assembly, or Drawing.
Go to "New Tab" -> Applications -> Renaissance Link Tab.

Supported links are limited by the source, not all links support iframes.
For some specific platforms, the correct embed link will need to be found.
Google docs are confirmed to work.

If no link is provided, a basic text editor is provided.
If text is written and a link is updated, the contents of the editor will be lost.
Removing an existing link and saving a blank link will make the editor appear again.

Contents of the editor are automatically saved every 10 seconds.
The editor is limited to 1mb of contents. Images will easily exceed this limit, so please be careful inserting images.
Updates to the contents are not automatically reloaded. This means that two people editing at the same time will over write each other's notes.
Notes are stored on the Renaissance server in plain text. Do not store sensitive information in the notes tab.
We cannot guarantee data integrity, do not use for business critical notes. All notes should be backed up to an external location by the user.

***