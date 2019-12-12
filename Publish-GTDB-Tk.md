### GitHub Release
Do not forget to:
* Change the VERSION
* Make sure all command ( in particular os.system(cmd) for pplacer )
* Check README

Pypi
* python setup.py sdist
* twine upload dist/gtdtk-version
* test with `pip install gtdbtk-version.tar.gz` in a new environment

### Prepare Package to publish
Run     
> python GTDBTk/scripts/verify_official_package.py --package_directory ~/release\<n\>/ --output_file gtdbtk.r\<n\>_data.tar.gz   
   
The script will check all files and generate a targz file at the end of the process
