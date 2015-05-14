# DataGrid Widget

## Introduction
DataGrid can help make your data stand out to your readers. Basically a grid is a kind of mini spreadsheet, commonly used to display details on master-detail forms. This tutorial takes a specific table from a json file or from the test file example and display it on a DataGridView. The datagrid widget has been designed to reduce development time and to require no specific knowledge from coding

    <script>
    require(["dojo/parser"]);
    </script>
    <script>
    var layout = [
        {label: 'Index', field: 'id' },
        {label: 'test', widgetType: "dostrap/form/buttons/Button", widgetLayout: {label: "@userName", type: "warning"}, events: [
            {"click": function () {
            }}
        ]},  // @ dynamic parameter, type:"i" static parameter
        {label: 'Date', widgetType: "dostrap/form/buttons/Button", getWidgetParams: function (item) {
            var params = {label: item.date, type: "info"};
            return params;
        }}
    ];
    </script>
    <body>
    <div data-dojo-id="storeData" data-dojo-type="dojo/store/JsonRest" data-dojo-props='target:"./json/data.json"'></div>
    <span data-dojo-type="dostrap/datagrid/DataGrid"
      data-dojo-props="structure:layout, store:storeData, pagination :{recordsPerPage:10} "></span>
    </body>    

In order to use a Dojo module or widget, you have to load the module with 'require(‘modulename’)' Layout is an array of structure which is the input to DataGrid Widget.

## Usage
There are two ways to create a widget instances - declarative and programmatic.

**Layout:**
  In dataGrid widget, layout consist of an `label, field, widgetType, widetLayout and getWidgetParams.
        
   **Label:**
   Label is nothing but the label given to an headerCell.
   
   **Field:**
   Field are the key words for mapping of the columns. For example here field consist of an 'id' it means whole Index column value is mapped from data store using key word 'id'. Snippet shown below.
    
    var layout = [
        {label: 'Index', field: 'id' },
        {label: 'test', field: 'test'},
        {label: 'Date', field: 'date'}, 
    ];
![](https://github.com/appcoretechnologies/dostrap/blob/master/wiki%20images/labelandfield.png)
  **widgetType:**
  WidgetType is the type of widget to be loaded. For example here button widget is loaded. If widgetType is mentioned then we don't need to mention about field because widgetype itself will take care of mapping. Snippet shown below.

    var layout = [
        {label: 'Index', field: 'id' },
        {label: 'test', widgetType: dostrap/form/buttons/Button},
        {label: 'Date', field: 'date'}, 
    ];
![](https://github.com/appcoretechnologies/dostrap/blob/master/wiki%20images/button.png)

  **widgetLayout:**
  WidgetLayout consists of parameter of widgets. For example button widget as two parameter label and  type. Label parameter consist of special character '@' it means that input to button label is taken from data store. Snippet shown below.

    var layout = [
        {label: 'Index', field: 'id' },
        {label: 'test', widgetType: dostrap/form/buttons/Button, widgetLayout: {label: "@userName", type: "warning"}},
        {label: 'Date', field: 'date'}, 
    ];
![](https://github.com/appcoretechnologies/dostrap/blob/master/wiki%20images/buttonwithlabel.png)

if '@' is not mentioned then button label will be taken directly from the user file. Snippet shown below.

    var layout = [
        {label: 'Index', field: 'id' },
        {label: 'test', widgetType: dostrap/form/buttons/Button, widgetLayout: {label: "userName", type: "warning"}},
        {label: 'Date', field: 'date'}, 
    ];
![](https://github.com/appcoretechnologies/dostrap/blob/master/wiki%20images/staticparameter.png)

  **getWidgetParams:**
  getWidgetParams is an alternative method to read params, this method is used when user itself wants to take care of parameter. For example here the date is read directly through item and stored in variable params. Later params is returned back to function. Snippet shown below.

    var layout = [
        {label: 'Index', field: 'id' },
        {label: 'test', widgetType: dostrap/form/buttons/Button, getWidgetParams: function (item) {
            var params = {label: item.date, type: "info"};
            return params;
        }}
    ];
![](https://github.com/appcoretechnologies/dostrap/blob/master/wiki%20images/datewithbutton.png)

  **Events:**
  An Event can be something the browser does, or something a user does. Often, when events happen, you may want to do something. For example button widget is loaded and when button is clicked you want to get pop out message saying button is clicked , which can be handled in events.

  **Pagination**
  Pagination is the process of dividing (content) into discrete pages. Pagination can be used when there are very few records to be accessed, in which case all records can be returned, and the user can use JavaScript to view the separate pages. For example Here we are displaying 5 records per page and page button are divided according to the data present in data store. Snippet shown below.

    <span data-dojo-type="dostrap/datagrid/DataGrid"
      data-dojo-props="structure:layout, store:storeData, pagination :{recordsPerPage:10} "></span>

  