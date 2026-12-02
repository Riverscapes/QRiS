# QRiS Plugin

## [1.3.9] 1 Dec 2026

- Removed the "Export Project as a Zip File" option from the project right-click menu (added in 1.3.8) while we work out a safe way to do it. Zipping a project while QGIS has it open can capture database lock files and corrupt the project for whoever opens the zip [#1139](https://github.com/Riverscapes/QRiS/issues/1139)
- Removed the lock file warning shown when opening a project (added in 1.3.8). Opening a project creates `qris.gpkg-wal` and `qris.gpkg-shm` every time, so the warning could not tell a project that was not closed properly from one that is simply open [#1160](https://github.com/Riverscapes/QRiS/issues/1160)

## [1.3.8] 20 Nov 2026

- Export a whole project as a zip file from the project right-click menu [#1139](https://github.com/Riverscapes/QRiS/issues/1139)
- Stream gages are now labelled with their name on the map, and clicking a gage selects it in the Stream Gages panel [#1126](https://github.com/Riverscapes/QRiS/issues/1126)
- When you add or edit a DCE, the project tree now expands to and selects the new layer instead of leaving it hidden [#1161](https://github.com/Riverscapes/QRiS/issues/1161)
- New Design DCEs and As-Builts no longer start with a layer pre-selected, so you only get the layers you choose [#1136](https://github.com/Riverscapes/QRiS/issues/1136)
- Warn before opening a project if `qris.gpkg-wal` or `qris.gpkg-shm` lock files were left behind, which usually means the project was not closed properly or was shared through a cloud sync folder [#1160](https://github.com/Riverscapes/QRiS/issues/1160)
- Saving a feature in the attribute table's form view now refreshes the table so the new values appear straight away [#1141](https://github.com/Riverscapes/QRiS/issues/1141)
- StreamStats results keep their units (e.g. "91.1 ft3/s") instead of showing the number on its own [#1146](https://github.com/Riverscapes/QRiS/issues/1146)
- Renaming an analysis now updates the name in the project tree [#1154](https://github.com/Riverscapes/QRiS/issues/1154)
- Fixed analysis values not displaying or calculating correctly in QGIS 4, where zonal statistics returned NumPy values instead of plain numbers [#1121](https://github.com/Riverscapes/QRiS/issues/1121)
- Distribution analysis counts are shown as whole numbers instead of long decimals [#1144](https://github.com/Riverscapes/QRiS/issues/1144)
- Double-clicking a basemap in the tree adds it to the map [#1140](https://github.com/Riverscapes/QRiS/issues/1140)

## [1.3.7] 29 Oct 2026

- Removed asynchronous tasks from creating and loading projects to avoid race condition that affects loading intrinsic metrics.

## [1.3.6] 28 Oct 2026

- Avoiding removing intrinsic protocol during layer cleanup [#1149](https://github.com/Riverscapes/QRiS/issues/1149)
- Trying to use Karla font for MatPlotlib charts
- Fixing Open file dialog in export screen.

## [1.3.5] 22 Oct 2026

- Fixed issue where intrinsic protocol does not appear in new projects
- Fixed acknowledgements on about screen.
- Miscellaneous NWP wizard improvements

## [1.3.2] Oct 11 2026

- First version of the NWP27 wizard

## [1.3.1] Sept 16 2026

## Fixed
- Missing intrinsic analysis protocol
- Centerline output with too many verticies #1093
- Fix transformation on 'import context vector from' 'layer in map' #1104

## Changed
- Streamlined some smoothing parameters for centerline tool


## [1.3] Aug 20 2026

### Fixed
- Bug with virtual field enum
- Bug when multiple system protocols exist
- Bug when inserting protocols on project load
- Bug with log messages
- Bug when loading fonts from settings
- Bug with integer conversion for DoubleSlider Widget
- Bug with cross section angles #1100
- Cross Section Dockable Panel UI improvements #1101
- Groupbox issue on About form for MacOS #1094
- Fix button width for "..." buttons #1095
- Failing to restore project SRS, zoom to project bounds on project load #1096
- Bug with AOI Zonal Statistics cancel #1097


## [1.2.5.4] Aug 10 2026

### Changed
- Refactored using Ruff Linter
- Refactored plugin to use QGIS 4 and maintain compatibility with QGIS 3
- Migrate user settings to QgsSettings


## [1.2.5.3] Jul 20 2026

### Fixed
- Uploader bug: fix project.rs.xml file not retaining warehouse tag #945

### Changed
- Change menu text for project upload #945
- updates to intrinsic metrics #960, #1074

### Added
- Update QRiS Project Settings for Selection Color #1088


## [1.2.5.2] Jul 8 2026

### Fixed
- Make sure Add to Map checkbox does not appear on form for existing Sample Frames
- Bug with Adding All Layers With Features from DCE Parent Node #1022

### Changed
- Cosmetic and functional updates to Profile, Cross Section and Sample Frame Forms #963, #964
- Minor changes to Geometry Statistics Tab for Inputs
- Include Designs & As-Builts in Analysis Over Time View #1042

### Added
- QViewer Uploader in QRiS #945
- Store And Use SRS in the QRiS project #225


## [1.2.5.1] Jun 23 2026

### Fixed
- Intermittent Sample Frame order issue #776
- Clean up Sample Frame Categories #965

### Added
- Objective and Conditions for Sample Frame Features #1076
- Set Cross Section and Sample Frame order by centerline Tool #776


## [1.2.5] Jun 17 2026

### Fixed
- Fix bug with zonal stats error with in memory layer

### Changed
- Minor update to right click menu labels for DCE Layers Import
- Moved Climate Engine datasets json to synced resources folder

## [1.2.4.4] Jun 16 2026

### Fixed
- Error When Creating Design #1079
- Add to Map Not Adding Layers to Map #1080
- Fix gradient and elevation metric bugs #1068, #1045
- Attachments Deleted in QRiS Still Show in the Attachments Folder #1081

### Changed
- Automatically set new custom metric usage to 'metric'
- Vicinity map to use AOI, VB, and Sample Frames as needed #1055
- Add grid to discharge chart

### Added
- Add tab to attachments to show what it is referenced by #1049


## [1.2.4.3] Jun 9 2026

### Fixed
- Various Bandit security issues
- Cannot Select Sample Frame in Climate Engine #1071
- Stream gauge metadata error #1073
- Fixed cluttered event library controls #1072
- Open Distribution Analysis for Selected Layer #1061
- No Calculation for Elevation Metrics in Riverscapes System Protocol #1068
- Fixed missing confirmation on Analysis Table export #1060
- Cleaned up Exports #1038
- Ensured charts respect default font when reopened #1040

### Changed
- Reworked Climate Engine API key #1070
- Refactored local QRiS resources
- Updated QViewer dependency to 2.0.4
- Updated plugin manager icon and home page link #1078
- Changed default setting in Analysis properties #1066
- Removed unsupported font features with matplotlib #1021

### Added
- Associate Attachments with DCEs #1052
- User Statistics Telemetry #1037
- Ability to specify custom manual metrics in project or protocol #987, #992, #879
- Add Objectives and Condition fields for Projects and Designs #1076
- Ability to Import Raster from Layer in Map #1027
- Add ability to export discharge chart #1065
- Add tabular display and minor chart refinements to Stream Gauge Explorer


## [1.2.4.2] May 19 2026

### Changed
- Consistent Export Experience #1041
- Updated state resources for vicinity map (geojson) and stream stats (gpkg)
- Default Distribution Analysis Settings #1056
- Allow Copy or Import from Existing DCEs #988

### Added
- Add AOI Centroid to Map #1053
- Initial Vicinity Map #1055
- Statistics for Inputs #960
- Right click on project inputs to create new analysis #960
- Launch Distribution Analysis From DCE Layer #1057
- Browse Data Exchange Projects in Map Window #1058
- Sort and Organize Attachments #1048

### Removed
- Unused imports cleaned up
- Unused processing providers


## [1.2.4.1] Mar 29 2026

### Fixed
- wrong version in about dialog #985

### Added
- Intrinsic and RIverscape Metrics #960


## [1.2.4] Mar 26 2026

### Fixed
- Zonal Statistics error with non-spatial tables in Map #938
- Designs and Asbuilts missing in Analysis Properties #1005
- As-Builts Not Calculating Metrics #1006
- Incorrect symbology for Analysis Distribution chart #1007
- Fix compound marker (channel junctions) symbology in Distribution Analysis #1002

### Changed
- Improved Y-axis for Analysis over Time #1003, #1004
- Change Calculate Metrics to QTask with Progress Bar #1014
- Force gpkg to flush changes on all db write operations #1008

### Added
- Distribution Analysis enhancements for  "Non-Empty" features #1013
- Default chart fonts in settings #1012


## [1.2.3.4] Mar 20 2026

### Fixed
- Fix Query Builder to support Numeric and Multilist type fields #990
- Project XML sometimes created with duplicate spatial views #1015

## [1.2.3.3] Mar 17 2026

### Fixed
- Make sure QGIS vector edits are flushed to db #1008

### Changed
- Refactor chart and value exports to use common widget #1000
- Refactored Analysis Distribution to use same splitter widget as Analysis over Time

### Added
- Distribution Analysis: Included Tab with Attribute checklist to help reduce chart clutter #1001

## [1.2.3.2] Mar 12 2026

### Fixed
- Bug fixes for analysis distribution not loading

### Changed
- Clarify StreamStats UI Download Options #996
- Export Layer Attributes Updates #979 #997
- Add to Map Query Logic improvements #990

### Added
- Add Analysis Over Time View #994


## [1.2.3.1] Mar 10 2026

### Fixed
- Update USGS API changes to download Stream Gage Data #982
- Bring back StreamStats Flow Statistics #546

### Changed
- Change Climate Engine API to use Post to increase coordinate limits. #529

### Added
- Export Attribute table from DCE layers #979
- Add to Map with Filter for DCE Layers
- Add a Distribution Analysis #908
- Add Lock/Unlock All Layers in  Project Node #986


## [1.2.3] Feb 13 2026

### Fixed
- Metrics Uniqueness not being recognized by protocol #959
- Make sure denominator usage is available for inputs #937
- Fix calculation for densities #954
- Metric Filters for Available Calculations Not Displaying Properly #957
- Densities Calculating for Metrics with Zero Values #953
- OGR memory layer bug with Gradient metric #967
- StreamStats API changes #966
- Layers from experimental protocols not showing up in layer picker in new DCE form #971
- Missing basin characteristics in Catchment Delineations #966
- Fix error if no events to use as template for design or asbuilt
- Add date label to event library, fix sorting bug

### Changed
- Changes to Create New Analysis/Analysis Properties Form #933
- Layer Groups are Reversed in DCE add all to Map #868
- Analysis Properties Updates #933
- Layer Locking Updates #901
- Uncertainty improvements in Analysis/Metrics #941
- Metric Value User Interface Improvements #866
- Add attribute check for metric calculations #777
- Updated handling for deprecated protocols
- Manual Values Don't Exceed 100 in Analysis #860
- DCE picker for Analyses #947
- Refactor of Analysis Metrics Table
- Allow Uncertainty to match match metric value constraints #955
- Set default Analysis Properties filter to match state of DCE #958
- Protocol Field Values Limited to 100 QRiS v1.2.2.2 #956
- Make project export automatically create a project.rs.xml #949
- Projects no longer have a project extents and unify aoi/valley bottom properties form #934
- Improved UX for Metric Calculation Errors #777
- Updates to proportion calculation #882
- Enable metrics for asbuilts, designs #689
- DCE Properties Redesign #944
- Allow selection of multiple platforms on DCE properties form #772
- Add value_required to DCE layer #499
- Change Properties Protocol Filter to Only Display Protocols in Use #970
- Add metric parameters to metric details form
- Improved tree management in dce and metric libraries
- Allow sortable headings in analysis table


## [1.2.2] Jan 10 2026

### Fixed
- Missing profile symbology #832
- Bug with show QRiS panel menu reseting open project  #891
- Re-enable undocking/resizing of the Analysis dockable panel #918
- Minor fix to area_proportion and sinuosity calculations


## [1.2.1.2] Jan 7 2026

### Fixed
- Bug when updating metric with no description.
- Centerline tool bug when selecting polygon on map
- Centerline Statistics Display Issues #851
- Metric Analysis Densities Not Exporting Correctly #907
- Fix broken doc links

### Changed
- Centerline symbology reference #832
- Enhance labels for Zonal Statistics #913

### Added
- Double click Context Layers to Add to Map in QRiS Tree #914


## [1.2.1.1] Dec 19 2025

### Fixed
- New Valley Bottoms and AOIs not showing up in dropdown menus #906
- Metric definitions not updating properly #860
- Metric Enhancements, including sinuosity, gradients, and Input Layers  #882 #898 #861
- Make sure Zonal Statistics is plumbed correctly to all polygons in AOI or Riverscape or Sample Frame #902


## [1.2.1] Dec 8 2025

## Changed
- Icons updated to svg format

## [1.2.0.7] 2025 DEC 8

### Fixed
- Error if QGZ File on different drive than QRiS project #892
- Fix messaging if import layer from dce fails
- Fix Units in Analysis Export and fix 'percent' bug #835, #884

### Changed
- re-enable toolbar menu after open project task finished, even if error occurs


## [1.2.0.6] 2025 DEC 5

### Changed
- Changed panel close behavior and add show panel menu item #890, #891
- Default "Remove Project Layers" Options Checkbox to On #893


## [1.2.0.5] 2025 DEC 02

### Added
- Ability to Lock Layers in QRiS to Prevent Deletion/Alterations by Others #876

### Fixed
- Sample Frame Widget updates to handle valley bottom and AOI types (preventing Climate Engine Explorer from loading)
- Check and repair malformed json when loading project from database

### Changed
- Refactor reading and setting metadata in DBItem model
- DB Migration: add metadata field to EventLayers table

## [1.2.0.4] 2025 NOV 21

### Fixed
- Project xml files not correct for DCEs #881
- Make sure updating an existing db_item will update the project.rs.xml
- Only show dce layer data loss warning once #878


## [1.2.0.3] 2025 NOV 14

### Fixed
- Adding All DCE and Context Layers to Map is Reversed #868

### Changed
- Copy DCE (and all layers) metadata over to Realization metadata in Riverscape project #583
- Make sure spatial views are cleared on db_item delete
- Housekeeping: remove some unused imports
- Layer Type Removed from Layers with Identical Names When Reopening a DCE in QRiS #828
- Refactor export to remove xml and view generation


## [1.2.0.2] 2025 NOV 11

### Fixed
- Unable to create Data Capture Event due to database locking #871
- Bug when setting Project Bounds in AOI #865
- Bug with direct add from Riverscapes Viewer to QRiS Project node # 870

### Changed
- Reorder project tree parent items #867
- rsxml module import check


## [1.2.0.1] 2025 NOV 6

### Changed
- QRiS Projects generate a constant Riverscapes Studio project.rs.xml file #843
- QRiS Projects load as an asynchronous QgsTask

## [1.1.17] 2025 OCT 23

### Fixed
- Duplicate Batch Edit QRiS Attributes When Selecting QRiS Layer #842
- Can't Delete Metdata Rows in QRiS Properties When Creating New Project #841
- Changing Raster Type When Importing Hillshade into QRiS

### Added
- Add option to direct RS Viewer layers into specific  QRiS nodes.

### Changed
- Change initial docking to the right #838


## [1.1.16] 2025 OCT 17

### Fixed
- Error When Trying to Open Properties for Older QRiS Project #839
- Metric export: use the current display units and are included in column names. #835, #836. #617, #618,

### Changed
- Change QRiS panel so it opens as full dock #838


### [1.1.15] 2025 OCT 14

### Fixed
- Projects not to opening in version 1.1.14 #825
- Fix bug when updating metric definitions
- Deleting DCE in QRiS Doesn't Remove Layers from Map #827

### Changed
- Collapse Project Tree Nodes by Default #833


## [1.1.14] 2025 OCT 9

### Fixed
- Stability improvements for #604, #364, #823
- Force dce and pour point layers coordinate reference #820

### Added
- Add Deprecated Attribute to Metrics in Protocols #812

### Removed
- housekeeping: remove old json metric function


## [1.1.13] 2025 OCT 3

### Fixed
- Bug when exporting project using MacOS
- Add all layers to map from project node missing certain layers #820

### Changed
- Improve symbology on Cross Sections and Centerlines #809

## [1.1.12] 2025 OCT 1

### Fixed
- Include missing entry in project.rs.xml for attachments in project export
- Intermittent Sample Frame order issue #776
- Error when deleting a layer in a DCE that is part of a Planning Container #802

### Added
- Validate planning containers for export #803

### Changed
- QRiS Toolbar UI Changes #808
- Housekeeping: Remove old unused code from qris_toolbar.py


## [1.1.11] 2025 SEP 26

### Fixed
- Error on Import from Map Layer #792

### Changed
- Change Behavior for Experimental Protocols in DCE and QRiS Settings forms. #798


## [1.1.10] 2025 SEP 23

### Fixed
- Cannot close Analysis dock panel #793
- Fix check url if input is not a string
- Export Project with Planning Container Error #794
- Fix bug when not including analyses in export


## [1.1.9] 2025 SEP 19

### Fixed
- Error when metric has no description #763
- Some projects failing to fully export #751
- Project Bounds Not Updating When Exporting QRiS Project #764
- Problem exporting Climate Engine timeseries #731
- QRiS Basemaps should respect the Region setting from RViewer #726

### Added
- Allow Import from any non-project ToC Layer #634

### Changed
- Analysis dock panel is now locked down to avoid QGIS crash.
- Increment QRiS dependency to QViewer 1.0.4 #781


## [1.1.8] 2025 AUG 29

### Fixed
- QRiS: Critical Error when updating Plugin to 1.1.7 #750

## [1.1.7] 2025 AUG 21

### Added
- Ability to add new As-Built/Design protocols #679

### Fixed
- Fix RSViewer plugin dependency version #725
- Export failing to populate attribute fields in RSViewer #677
- Bug when trying to create new analysis and no sample frames exist in project
- QRiS Projects With Attachments Won't Export to Riverscapes Project #741

### Changed
- Change how rsxml module is imported #655
- Export improvements: include valley bottom option for bounds, set aoi option as default
- Rework export path as stopgap prior to implementing project.rs.xml file

## [1.1.6] 2025 JUL 25

### Added
- Add Link to Search Data Exchange for nearby RS Projects #664
- Add Attachments to QRiS Projects #663
- Add generic "proportion" calculation to metrics #687

### Changed
- Improve logging message when trying to load rsxml module

## [1.1.5] 2025 JUL 11

### Fixed
- Fix structure and active valley metrics #666
- Zonal Statistics error with xyz/web services; Add export function #665
- Export to Riverscapes Project bug #655
- Remove Beta phase language in About from #654

## [1.1.4] 2025 JUL 03

### Fixed
- Date Widget Bug on Climate Engine Map Tile Form #661


### Fixed
- Climate Engine Not Working due to missing manifest file #657

## [1.1.3] 2025 JUL 03

### Fixed
- Error When Trying to Update Properties for As-Builts #656, #657
- Climate Engine Not Working due to missing manifest file #657


## [1.1.2] 2025 JUN 20

### Added
- Support for importing features from geojson files #644

### Fixed
- Features not deleting when Layer is Deleted from DCE #646
- Broken documentation links

### Changed
- Better centerline error message #609
- Allow raster slider to produced non-smoothed polygons as output #628

## [1.1.1] 2025 JUN 09

### Fixed
- Import DCE Attribute Mangement improvements and bug fix #579, #566
- Error if metadata field for a feature is null in 'Batch Edit QRiS Attributes' #630
- Error when deleting empty layer from DCE #616
- Raster Source Appears as Numeric Values When Exporting from Riverscapes Viewer to QRiS #645
- Default event representation should be None, not 0


## [1.1.0] 2025 JUN 02

### Added
- Protocol Library for adding DCE layers and metrics to a project
- Add Logical Attribute Fields to Metadata Widget #285
- Slider Widget for DCE Layer Attributes #571
- Allow mulitple values for list fields (as checkbox) and support for field visibility #572
- Re-added Brat CIS Protocol #569
- Beaver Census Protocol #551
- Added Climate Engine XYZ Map Tiles
- DCE Layer Details
- Local Folder for Protocols
- Added additonal pathways to get to analysis summary #624
- Label DCE Points in Time on Climate Engine Graphs #626
- Add Warning when Calculating Sinuosity if lines run outside of sample frame #516
- Add metric details form to metrics #637
- Allow multiple count fields in metrics #637

### Fixed
- Unable to import existing valley bottom shapefile #568
- Error When Trying to Import Temporary Layers as a Valley Bottom #580
- Misspelling of 'Geomorphic Unit Extents' under DCE #577
- Fixed valley bottom id for analyses on migration
- Add To Map error for Analysis and Planning Containers
- Fix new project path when browsing to different folder.
- Analysis properties form not displaying and metric calculation errors if valley bottom is None
- Bug when event rasters not in project (i.e. from export)

### Changed
- Migrations for protocols, layers, metrics to support protocol library
- Making Input Values and Channel Type match for 'Active Channel Lines' when Importing into QRiS #578
- Issues with manual metric entry #557
- Climate Engine API Update #612
- Prevent metric calculations when required layers are missing from DCE


## [1.0.11] 2025 APR 10

### Added
- hand symbology for detrended surfaces

### Fixed
- Unstable RSXML module import causes QGIS to crash
- Prevent project bounds consisting of a single point or line during export #610

### Changed
- Riverscapes Viewer dependency updated to >= 1.0.3


## [1.0.10] 2025 MAR 12

### Fixed
- Import features error when clip geom is of type multipolygon #589 #531
- Error opening DCE properties with migrated valley bottoms #573
- Import Valley Bottom from Temporary Layer or Shapefile Bug #568, #580
- Cleaned up aoi and valley bottom views for exported projects
- Fixed error with valley bottom migration if vb_features does not exist

### Changed
- Use RS Layer name instead of fc name for Import to QRiS #590

### Removed
- Removed old unused dce layer configuration functions


## [1.0.9] 2025 JAN 24

### Added
- Allow clip to AOI when importing existing feature class into DCE layer #562

### Fixed
- Bugs with AOI properties form (unique name constraints)
- Promote to Valley Bottom Icon
- Fix Virtual Area Fields and VB,AOI field fixes #564
- Mapping multiple fields in an existing feature class to DCE Layer causes error #552

### Changed
- Analysis allow for metrics to be calculated for AOI's and Valley Bottoms #561
- Add AOI's and Valley Bottoms to Climate Engine #561
- Import Field Mapping Form improvements #552


## [1.0.8] 2025 JAN 14

### Added
- Add Clip Option when importing valley bottom features from temporary layer #555

### Fixed
- Resizing Analysis Window Causes Crash #535
- Promote watershed delineation to AOI bug #554
- Bug with message log when exporting project #558
- Bug with plotting non-numeric values in stream gage data #553

### Changed
- AOIs and VBs now stored in db as Sample Frames to support future metric capability #550
- Clean up migration code so it rolls back properly if an error occurs
- Do not recreate legacy layers when opening an existing project


## [1.0.7] 2024 DEC 13

### Fixed
- Added Missing Valley Bottom Symbology #548
- Fix First Time Creating New Project Bug #545
- Adding WMS as Surface Throws Error #544

## [1.0.6] 2024 DEC 06

### Added
- Specify a default export folder in settings #537

### Fixed
- Bug with missing DCE Layer Features in project export #539
- Update Project path on browse to path button on New Project Form #538
- Bug with Ignore Fields radio button on Import Features Form #542


## [1.0.5] 2024 NOV 15

### Added
- Ability to sort rasters by type or metadata tags #523

### Changed
- Climate Engine API changes #532


## [1.0.4] 2024 NOV 01

### Added
- Added transactions to speed up import feature classes

### Fixed
- Promote to AOI metadata bug
- Metadata bug fixes (promote to aoi, import from RS project)
- Bug with import feature class if source and dest DataSource are the same.

### Changed
- Change "Watershed Catchments" to "Catchment Delineation(s)" and add layer group when adding to map #527
- Promote catchment to AOI as single feature instead of exploding geometry.


## [1.0.3] 2024 OCT 25

### Fixed
- QRIS plugin fails to load for older versions of QGiS #522

### Changed
- Switch Create Project Workflow #514
- QRiS System metadata visible by default


## [1.0.2] 2024 OCT 23

### Added
- Show "System" metadata to the user. #498
- Batch edit feature attributes #480

### Fixed
- Bug with analysis in project export
- Limit metric selection to only what metrics are selected for analysis in the Analysis Explorer #510
- Analysis Properties form not loading metric/indicator status

### Changed
- Climate Engine Explorer Improvements #515


## [1.0.1] 2024 OCT 08

### Added
- Mirror properties/metadata when automatically creating hillshade #470
- Move metadata along with layer when the layer is promoted to another feature #439

### Fixed
- Raster slider export polygon not working #511
- Riverscapes logo on plugin #280
- Allow importing features from File Geodatabases #502
- Metadata tab stability improvements


## [1.0.0] 2024 SEPT 19

### Added
- Additional Tool Tips #200

### Fixed
- Create Sample Frames form bugs #506
- Analysis over Time not working in Analysis Explorer #463
- Better display of date labels in Analysis Exlorer #464

### Changed
- Better Aquisition Date usability for Import Raster Form #469

### Removed
- Experimental plugin designation #496


## [0.9.5] 2024 SEPT 18

### Added
- Clickable metadata hyperlinks #250
- Source Project URL added when a layer is imported from Riverscapes Viewer #349

### Fixed
- Structural Elements attribute form logic #304
- Wrong Unit Conversions for Analyses Metrics table #503

### Changed
- Modified Export Project form to enhance user experience when exporting an existing project #363

### Removed
- Brat Vegtation Suitability Layer #455


## [0.9.4] 2024 SEPT 17

### Added
- Added the generate centerline tool to Riverscapes Valley Bottoms #440
- Allow cross section clipping to be VB Polygon from Riverscapes Node #441
- Structural Elements form updated to include attributes based on logic #304
- Ability to update existing project export #363

### Fixed
- Error importing existing profiles when using mask/AOI clip #472
- Metrics Failing to update due to Unique name constraint #491
- Error when trying to edit properties of DCE (As Built) #451

### Changed
- Moved QRiS Symbology folder to RiverscapesStudio resources folder #487
- Changes to Vegetation Extents layer #455
- Changes to Geomorphic Units Layers #466
- Make Sample Frames 'create from QRIS features' defualt polygon layer to Riverscapes node Valley Bottom #443

### Removed
- Removed the generate centerline tool from Context Polygons #440
- Temporarily disbale BRAT CIS layers #454


## [0.9.3] 2024 SEPT 11

### Fixed
- Metrics fail to update due to Unique Constraint Violation #491
- Missing Sample Frame Features in project export
- Delete unused event rasters in project export

### Changed
- Improved environment loading
- RS Viewer dependency updated to 0.9.4

### Removed
- RSXML Module (replaced with Riverscapes Viewer dependency)

## [0.9.2] 2024 SEPT 05

### Added
- Valley Bottoms to project export

### Fixed
- Project Export Bug with Pour Points in project
- Bug when opening project when a context raster is associated with an event
- Added missing tables to gpkg_contents

## [0.9.1] 2024 AUG 30

### Added
- Metric Calculations for Riverscape Length and Area (ability to calculate metrics from user selected 'inputs' layers) #478

### Fixed
- Centerline not appearing in 'Create Sample Frame from QRIS features' until closing and reopening project #444
- Cannot import temporary layer into Sample Frame #471

### Changed
- Change "Calculate All" text to "Calculate" in Analysis #465
- Better DCE chooser for Basis for Design on Designs Form #482
- Uncalculated metrics now show up as null in the analysis table #477


## [0.9.0] 2024 AUG 23

### Added
- Planning Container for DCEs #473
- Date Label attribute for DCEs #479
- New layers for Beaver Dam Censusing #448

### Fixed
- Don't collapse Data Capture Events node on project tree after every 'Add DCE' event #474
- Overlapping checkboxes on Import Surfaces From #468

### Changed
- Risk Potential Layers moved to DCE's #473
- Several Layer updates for upcoming LTPBR 2.0:
  - Vegetation Extents #455
  - Dam Crests #457
  - Centerlines #458
  - Active Channels #459
  - Inundation #461
  - Geomorphic Units Layers #460, #466
  - Risk Potential Layers #467
  - CEM Layer #332
  - Structure Types #297

### Removed
- Planning DCEs #473
- Representation attribute in DCEs #479


## [0.3.27] 2024 AUG 09

### Fixed
- Attribute Bug on New DCE Layer Feature Creation #442
- Fix bug when exporting project for upload to Riverscapes Data Exchange #419

### Changed
- Update rsxml to 2.0.6
- Housekeeping: Move metadata widget to widgets folder

## [0.3.26] 2024 JUL 02

### Added
- Promote Line Scratch Vector to Profile #424

### Fixed
- Attribute values not reseting to default when changing between features in DCE feature form
- Migration Error for MacOS #432
- Error when exporting all Metric Values from Analysis #430
- Edit DCE Properties Error #321
- Sample Frame Form bugs #421 and #422

### Changed
- Metadata Field Widget now uses MultiLineText for notes #429
- Do not include Planning Layers in a Data Capture Event


## [0.3.25] 2024 JUN 28

### Added
- Riverscapes Valley Bottoms as new Input type
- DCE Properties form allows for specifying associated valley bottoms #398
- Initial Analysis Summary Explorer

### Changed
- Allow for metric definitions to be updated
- Provide modifications to design as-built form #268
- Provide modifications to design properties form #267


## [0.3.24] 2024 JUN 20

### Added
- User friendly variable descriptions for Climate Engine Explorer #383
- Import Metric Definitions using Riverscapes Viewer #426

### Fixed
- Missing Planning layers for Planing DCE

## [0.3.23] 2024 JUN 10

### Added
- Planning Layers and DCE type #391
- Select all / none buttons for metrics on create analysis form #414
- Add select all/none button for layers in Export Project form
- Metric units and unit conversions #415

### Fixed
- Fix type for Remove Layer setting on project close #418
- Analysis Bugs #417
- Export project bug with sample frames #308
- Error when trying to go to properties of a watershed catchment #420
- Error promoting context polygon to Sample Frame #423
- Bug when opening Sample Frame Properties Form

### Changed
- Ignore stream gages during project export
- Better descriptions for Analysis Icons #386
- Improved signal/slot connections for Analysis Form


## [0.3.22] 2024 MAY 30

### Added
- Add a source dropdown in surfaces properties. #395

### Fixed
- Adding a Null geometry to envelope causes null envelope error when exporting project #308

### Changed
- Skip empty DCE layers when exporting QRIS project #409

## [0.3.21] 2024 MAY 24

### Added
- Sort by Date for DCE's in Project Tree #392
- Sort by Date and Raster Type for Surfaces in Project Tree #393
- Remove all project layers on project close option in settings #314
- Add associated surfaces when layer is added to map #387
- Attribute Value Mapping when importing from Temporary Layer #323
- Populate Climate Engine Metadata Tab #400
- Full Date Range button for Climate Engine Explorer chart
- Add Orthomosaic and Satellite as Raster Types #384

### Fixed
- Export Project bug when no metrics are in analysis
- Bug when importing temporary layers #226
- Error When Trying to Import Existing Feature Layer as Sample Frame #362
- Metadata DCE type in project.rs.xml is wrong for AsBuilts #406
- Visualization issues for some Climate Engine timeseries #382
- Fix project export spatial views for symbology #40-5

### Changed
- Refactored ImportTemporaryLayer to better match ImportFeatureClass


## [0.3.20] 2024 MAY 17

### Added
- Right Click delete for downloaded stream gages and climate engine metrics
- Provide descriptions of Climate Engine variables as url link #383
- Add edit button to left of metric calculations in Analysis #255
- Add 'Remove All' button to regular DCE #388
- Double click layer in project tree adds to map #390
- Sort DCE and surfaces by name

### Fixed
- Bug preventing Climate Engine data export
- Error when no Stream Gages found to download #376
- Stream Gage error if map layer not in map #377
- Watershed Cachements/StreamStats Error #378
- Error When Generating Sample Frames from Cross Sections #361

### Changed
- Better stream gage download messages
- Make Sample Frames appear above Surfaces when Added to QGIS #381
- Specify geometry type for duplicates in available layers for regular DCE #389
- update project export project type to Riverscapes Studio

### Removed
- Remove gpkg references to old lookup tables


## [0.3.19] 2024 MAY 09

### Added
- Climate Engine Explorer

## [0.3.18] 2024 MAY 01

### Added
- Stream Gage Explorer

## [0.3.17] 2024 APR 17

### Fixed
 - Bug when creating manual cross sections
 - Duplicate Metadata warning when imorting Riverscapes layers from Viewer
 - Bug when importing temporary layer to cross sections
 - Update Zonal statistics tool help url link

### Changed
- Temporarily disabled Zonal Statistics Tool settings (units not currently implemented)

### Added
- Re-added length and area virtual fields to dce layers

## [0.3.16] 2024 APR 11

### Fixed
- Better handling of RS project metadata
- Failure adding metadata to surface on import

### Changed
- initialize MetadataWidget on toolbar load

## [0.3.15] 2024 APR 09

### Added
- Area Proportion metric calculation
- Ablilty to delete metrics from the project

## [0.3.14] 2024 MAR 27

### Added
- First version of custom metrics tool
- JSON Schema for custom metrics
- JSON metric definition files for jam and dam densities

### Fixed
- Basemap url bug in QGIS 3.30+
- DCE Event layer text does not update when DCE layer is imported

### Changed
- Max Cross Section length changed to 5km

## [0.3.13] 2024 MAR 01

### Fixed
- Improved export RS project stability
- Bug with project bounds extents
- "No Feature Count" raster error when traversing tree
- Make sure associated hillshade is added to map if raster is a DEM
- Make sure event layer display name is not empty when copying from existing DCE
- Resize analysis column width on to fit contents
- Remove pour point and catchment from map when deleted from project
- Remove event layer and empty parent nodes from project tree when removed or deleted from the dce
- Updated save centerline to work with metadata widget and store system metadata

### Added
- Retain symbology when importing from Riverscapes Viewer
- QRIS settings menu with ability to change default dock side
- Expand and collapse child node context menus added to project tree

### Changed
- Minimum QGIS version set to 3.28
- Metadata Widget to store three different types of metadata: system, attribute and (user) metadata

### Removed
- Unused export design as rs project form and code

## [0.3.12] 2024 FEB 13

### Fixed
- Fix tuple typing bug that prevented installation on some systems

## [0.3.11] 2024 FEB 12

### Fixed
- Reenable Import Temporary Layer to aoi and sample frames
- Reenable Promote Catchments to AOI

### Added
- Promote Context Vector Polygons to Sample Frames

## [0.3.10] 2024 FEB 09

### Fixed
- Project tree layer remains "empty" after digitizing
- Pour Point symbology
- Catchment Polygon symbology folder error
- Surfaces (rasters) symbology error
- Import Existing Vector Layer to Context bugs
- Import Temporary Layer to Context bug
- Import Profile form bug
- Re-added Add Photo to Observation Points
- Copy from Existing DCE produces Coordinate Reference Error

## [0.3.9] 2024 JAN 30

### Changed
- Layer names changed to remove parentheses
- Updated user messages when importing dce feature classes

### Fixed
- Spelling error with Structure Type list
- Bug when loading surfaces in project tree prevents project from opening

## [0.3.8] 2024 JAN 25

### Added
- Dam Density Metric
- Jam Density Metric

### Changed
- Sample Frame database schema changed
- Create new Sample Frame
- Create Sample Frame from QRiS layers
- Import Sample Frame from Feature Class
- Reset schema migrations

### Fixed
- Metadata attribute editior widget bug fixed

## [0.3.7] 2024 JAN 12

### Added
- Right click menu to add all child layers to map
- Feature Count turned on for QRiS layers
- Layer in Edit Session highlighted in Project Tree
- Project Tree opens in partially collapsed state
- Project Tree layers indicate if they are empty containers (no features)
- Check that gpkg is a valid QRiS project on opening

### Fixed
- Acknowledgements Text
- Bug when adding layer to tree in hierarchy
- Bug when exporting project with an analysis
- Import DCE Layer bug with certain invalid geometries
- Null json values cause error when opening a project
- As-Built Group placement in layer ToC

### Removed
- References to old qrave plugin

## [0.3.6] 2023 DEC 21

### Changed
- Updated schema for DCE layers
- Updated schema for As-Built Surveys
- Added default Notes field to all DCE layers
- Updated qrave integration to use Riverscapes Viewer
- Map Manager finds symbology based on logical folders (project folder, qirs resources folder, shared resources folder)
- Additional icon updates

### Fixed
- Bug with importing dce features with same name in attribute table
- Check to make sure sample frame has at lease one feature before creating or opening an analysis
- Fixed attributes not updating when digitizing features
- Fixed bug when loading attributes into Metadata Widget

## [0.3.5] 2023 DEC 14

### Changed
- Updated icons
- Help page updates

### Added
- Setup hierarchy for project tree and layer TOC

## [0.3.4] 2023 DEC 08

### Changed
- Import Feature class task restructured
- User can export sections of qris project to riverscapes project
- DCE metadata json restructured

### Added
- Success message for project export
- Refresh layer after importing dce features (to update symbology and attribute table)
- Project checks DCE metadata structure on opening (with user option to update)
- Check for duplicate output fields when importing dce feature class

## [0.3.3] 2023 NOV 22

### Changed
- Updated layer schema for LTBPR Base

### Fixed
- bug when lookkup table is empty

### Added
- Project Tags

## [0.3.2] 2023 NOV 17

### Changed
- Update import feature class tool to store attributes in metadata json

### Fixed
- Bug with exporting rs project when no photos exist

## [0.3.1] 2023 OCT 23

### Added
- Import photos to Observation Points

### Changed
- Design layers

### Fixed
- Metadata attribute form widget retains existing values when making edits

## [0.3.0] 2023 OCT 18

### Added
- Export QrIS Project to Riverscapes XML project
- Metadata widget for editing layer attributes from json

### Changed
- DCE and design now stored as three feature classes (points, lines, polygons)
- Updated icons

## [0.2.7] 2023 SEP 12

### Added
- rsxml pip module for parsing riverscapes xml
- Export LTPBRDesign Riverscapes Project

## [0.2.6] 2023 SEP 07

### Added
- Ability to create new dce from existing dce
- Ability copy dce features from existing dce
- Import temporary layers to context

### Fixed
- Bug with transforming features from temporary layer
- Bug when importing features with empty geometry
- Thalwegs missing metadata field
- Missing warning message when dce date is invalid

## [0.2.5] 2023 SEP 01

### Added
- Metadata Widget for profiles, masks, cross sections, and context vectors
- Warning and prevent user from importing vrt rasters
- Added xls format to export metrics table
- Ability to export multiple analyses as one table

### Fixed
- Bug with Import context vectors
- Bug with promote catchments to aoi
- Make geometries valid for zonal stats tool
- Better warnings for centerline tool
- Refresh map after importing dce features
- Raster layers causign bug with edit session locking
- Clean any invalid geometries when creating catchments
### Changed
- Reworked code for export metrics table


## [0.2.4] 2023 AUG 22

### Added
- Add Delete Right-Click to Watershed Catchments
- Ability to import temporary layers to qris project

### Changed
- Limit editing to only one QRiS layer at a time (does not apply to non-QRiS layers)
- Disabled exporting metrics table to excel format (temporary)
- Right Click "Edit" menu changed to "Properties" and associated window titles fixed

## [0.2.3] 2023 AUG 15

### Added
- Export Metrics Table to csv, json, or xlsx

### Fixed
- Bug when saving DCE properties
- Window title for Calculate All Metrics Form
- Analysis table column size depreication warning.

## [0.2.2] 2023 AUG 4

### Added
- Promote scratch vector to AOI

### Fixed
- Bug with missing json import when creating new project

### Changed
- Dockable window improvements and form updates
- Copy Feature Class Task depreciated in favor of using the updated import feature class task
- First cross section is now at the at the first interval of the spacing distance, not the start of centerline.

## [0.2.1] 2023 JUL 28

### Added
- Import Feature Class to Data Capture Event
- Promote Watershed Catchment to AOI mask
- View and edit project metadata in project properties form

### Fixed
- Window does not close when editing project properties

### Changed
- Depricated import mask function (replaced with import feature class task)
- Relaxed rules for empty values in suggested metadata

## [0.2.0] 2023 JUL 14

### Added
- Compression for copy rasters
- Tool Tips for analysis, centerlines and cross sections
- Metadata widget for raster import

### Fixed
- Bug with path utilities import
- Able to change raster type after import

## [0.5.0] 2023 APR 21

### Added
- Help button and description for Metrics
- Units to metric values (as lookup table)
- Status icons for analysis table
- Calcuate all button and logic form
- Metric vs Indicator filter on analysis Form
- Tolerance and display settings for metric values
- Brat CIS schema and model
- Import Riverscapes Metadata from QRave
- Documentation buttons added to Metric selection from
- metadata field added to all tables in gpkg
- QRIS project Database migration versioning
- Raster Symbology added to qris

### Changed
- Qrave (QRV) integration
- Moved analysis table to the right side dock
- More explicit closing of dock widgets
- Added orphaned layers and hid design layers from DCE form
- All forms have help button with web documentation stubbed out
- Remove 'mask' terminology from qrs
- Basemaps now derived from QRave
- zoom to layer extent if no other layers are in map (other than basemap)
- Disabled Stream Flow Stats (temporarily)
- Adding DEM to map will automatically add hillshade if it exists

### Fixed
- Clip raster to AOI when importing
- Analysis Frame and event fixes
- Clear metic values when sample frame is changed
- Gradient metric bug with spatial reference
- Bug when importing sampling frame with aoi mask
- Saving and Loading metric value uncertainty
- Cleaned up windows paths
- Improved Brat CIS context buffer
- bug when rejecting export raster slider

## [0.1.15] 2023 MAR 22

### Fixed
- Clipping vector on import bug
- Set Qrave dependency in metatdata.txt

## [0.1.14] 2023 MAR 21

### Added
- QRave plugin dependency
- Import Riverscapes Layer from QRave into QRiS as Context layers
- Open an existing Analysis
- Automated metrics (Sinuosity, Gradient)
- Add hillshade to DEM
- Initial raster type dropdown is derived from raster tname when importing
- Limit one DEM per DCE

### Fixed
- Analysis column size on window resize
- Analysis Table read-only
- Centerline error when polygon projection is not EPSG 4326
- Not implemented message when adding transect profiles
- Raster Slider layer picker window bug
- Event layers duplicated when editing surfaces in event properties
- Event layers in project tree removed when removed from event properties

### Changed
- Symbology now coming from QRave

## [0.1.13] 2023 FEB 24

### Fixed
- bug when saving manual analysis values (schema change)
- event id incorrectly set for event layers
- bug with edit event form

## [0.1.12] 2023 FEB 21

### Added
- Generate sample frames from Cross Sections
- Inverse Value option for Raster Slider
- Centerline tool for AOI polygons
- Sample frames for context polygons
- Labels for Sample Frames

### Fixed
- Save Raster Slider polygon bug
- Centerline Reset button fix
- bug with catchments node placement in project tree
- Analysis panel bugs
- Group layers expand when adding layers to map
- bug with DCE node placement in project tree
- bug with centerline and sample frame coordinate systems

### Changed
- Map manager improvements for raster slider
- Map manager improvements for centerline tool
- Centerline tool polygon selection tool
- Centerline tool ignores interior rings in polygon
- Centerline tool only retains the continuous section between the clip lines
- Map manager improvements for Cross Sections

### Removed
- method_to_map.py
- vectorize.py

## [0.1.11] 09 FEB 2023

### Fixed
- Desgin Form bug fixed

### Changed
- Schema updated to support design layers

## [0.1.10]

### Added
- Most Recently Used (MRU) Project Menu
- Add Google Satellite basemap on project load if ToC is empty
- user can clip regular mask by aoi when importing existing regular mask
- double click layer adds method to Data Capture Event
- Add Representation to events (includes lookup table and event table schema update)

### Fixed
- Clip rasters with aoi mask when copying
- Spatial refrence for centerline preview layers
- Copy feature class bug when output geopackage already exists
- vertical spacing in Data Capture Events form
- added missing non-spatial tables to gpkg_contents

### Changed
- Basemaps node removed for now (will add back in with riverscapes map manager integration)
- Reorganize toc layer order
- Reorganzie Tree menu
- Mask menu order
- New project browser folder title
- Custom project file name
- Create new project as QTask, additional user feedback during new project creation
- aoi masks saved in aoi_features layer instead of mask_features layer
- user can specify single date or date range in dce

## 0.0.1

First version. Everything is new. Everything is fine.
