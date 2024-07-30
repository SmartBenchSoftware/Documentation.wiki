
![4cc8ae87-7580-424d-a132-f5f192e3b2b3](https://github.com/SmartBenchSoftware/Documentation/assets/88866297/97bd0a06-fed1-44ba-ad6b-c5de903348af)

# About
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
# Part
***
### Configured Part Studio Export

The Configured Part Studio export tool allows the user to export all configurations of a part.

Select at least one file type from the list, along with at least one configuration option from each configuration table. The resulting zip archive will be uploaded to the current workspace. Configurations that produce invalid geometry may be omitted from the export.

***
### Export Variable values

The Configuration Value tool allows the export of configuration and variable values in this part studio for each possible configuration

By including the Onshape standard feature "Variable" in this part studio, this tool will record both assigned and measured values for each selected configuration. The resulting values will be uploaded to this document in a CSV file.

***
### Release Configured Items
The Release configured items tool adds all configurations of a part/studio/assembly to an existing release.

Currently limited to parts with named configurations.

***
### Release Export
The Release Export Tool will create a zip file containing all selected released items.

Start by selecting at least one part from any revision.

If any 3D files (such as parts or part studios) are included, you must select at least one File Type.

After the export is complete, the zip archive containing all selected files will be uploaded to the default workspace of this document.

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


# Drawing
***
### Configured Drawings
The Configured Drawing tool allows the user to generate configured variations of the current drawing.

For each configuration selected, a duplicate drawing tab will be created, and each reference in the drawing will be updated with the new configuration. Only the configuration references will be updated, the drawing views may need to be moved, and drawing metadata updated.

It is important to note that this will only work on drawings containing a single part studio reference.