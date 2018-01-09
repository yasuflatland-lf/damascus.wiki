## What's Damascus?
Damascus is a Liferay Blade tool extension for generating scaffoldings of Service builder portlet with CRUD functionality based on a configuration json file, base.json. 

Also Damascus assist to generate the custom template files specifically for your projects.

## What does Damascus generate?

* CRUD functionality with a model
    * CRUD api / corresponding jsp pages
    * Document & Library access field (if you have a corresponding field in base.json)
    * Assets required field (if you have a corresponding field in base.json)
* Workflow
* Search
* Categories
* Tags
* Trash box
* Comments (Discussion)
* Related assets
* Ratings
* Activities (The activities on the portlet will be recorded and visible on an activity portlet)
* Multiple service builder portlets at once

Damascus just generates the scaffolding codes, so you need to customize them according to your requirements. Please see [codes where you need to implement](https://github.com/yasuflatland-lf/damascus/wiki/3.-Where-requires-custom-implimentations) for more details.

Also, Damascus support custom template generation for your projects.