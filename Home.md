* Install Newman,Html reporter

>  Run npm install -g newman

>  Run npm install -g newman-reporter-htmlextra

To run the postman collection using newman follow this command

* newman run <collection_filepath> -e <environment_filepath>

To export output to a json file follow this command

* newman run <collection_filepath> -e <environment_filepath> --reporters cli,json --reporter-json-export outputfile.json

To get a html report 

*newman run <collection_filepath> -e <environment_filepath> -r htmlextra <output_filepath>

Follow this link to see the options with which you can run

[reporter-html](https://www.npmjs.com/package/newman-reporter-htmlextra)

