v1.0.4 (Oct 20, 2021)
* Restyled administrative panel
* Fixed bug where project couldn't be created
* Switched text validation library in administrative panel
* Add new panels in preparation for dynamic labelling
* Restyled dashboard selection table
* Fixed bug that prevented more than one categorical value from being selected
* Fixed resizing bug
* Refactor querying from graphQL

v.1.0.3 (August 16, 2021)
* Better UI usability like larger fonts, back button features, larger right hand navigation
* Search by cell ID feature
* Added local min/max bars on data filters
* Update scgenome dependency

v1.0.2 (August 4, 2021)
* Add support for masked chromosome regions with state -1
* Cleanup React code of unused variables

v1.0.1 (July 22, 2021)
* Fixed redirect on login bug
* Fixed refresh on delete in admin panel
* Fixed new account url bug

v1.0.0
* Login panel for restricted user read access. 
* Administrative panel with ability to:
    * Add/edit/remove projects
    * Add users to projects 
    * Add dynamic meta data columns to projects
    * Add/edit/remove users 
* Navigation area allowing users to see different projects and analyses
* Analysis dashboard with:
    * Copy number heatmap
    * Scatterplot
    * Violin plot
    * Chip heatmap plot
    * GC bias plot
* Ability to change different plot settings and highlight subsets of cells directly on plots