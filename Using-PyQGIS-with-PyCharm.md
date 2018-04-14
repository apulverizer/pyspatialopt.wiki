## Using PyQGIS with PyCharm!

To use PyQGIS with [PyCharm](https://www.jetbrains.com/pycharm/) you need to do several things:

1. Import the interpreter you plan to use
2. Add the following paths to the interpreter if they aren't already there:
  1. \<qgis_path>\bin
  2. \<qgis_path>\apps\Python27\lib\site-packages
  3. \<qgis_path>\apps\qgis\python
  4. \<qgis_path>\apps\qgis\python\plugins
  ![alt PyCharm Interpreter Paths](https://github.com/apulverizer/pyspatialopt/wiki/img/pycharm_config.JPG "PyCharm Interpreter Paths")
3. Set the project interpreter to use the above interpreter
4. Run one of the examples (assuming you have Pulp and GLPK installed)