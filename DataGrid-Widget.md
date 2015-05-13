# DataGrid Widget

## Introduction
DataGrid can help make your data stand out to your readers. Basically a grid is a kind of mini spreadsheet, commonly used to display details on master-detail forms. This tutorial takes a specific table from a json file or from the test file example and display it on a DataGridView. The datagrid widget has been designed to reduce development time and to require no specific knowledge from coding

    <script>
        require(["dojo/parser"]);
    </script>  
    <script>
    /*set up layout*/
    var layout = [
        {label: 'Index', field: 'id' },
        {label: 'test', field: 'test', widgetType: "weblabs/buttons/button", widgetLayout: {label: "@userName", btnType: "warning"}, events: [
            {"click": function () {
            }}
        ]},
        {label: 'Date', field: 'date', widgetType: "weblabs/buttons/button", getWidgetParams: function (item) {
            var params = {label: item.date};
            return params;
        }}
    ];
</script>
In order to use a Dojo module or widget, you have to load the module with 'require(‘modulename’)' Layout is an array of structure which is the input to DataGrid Widget.

## Usage
Just as there are two ways to create a widget instances - declarative and programmatic.

    <body>
    <div data-dojo-id="storeData" data-dojo-type="dojo/store/JsonRest" data-dojo-props='target:"./json   /data.json"'></div>
    <span data-dojo-type="weblabs/datagrid/dataGrid"
      data-dojo-props="structure:layout, store:storeData, pagination :{recordsPerPage:15,} "></span>
    </body>    

**data-dojo-id:**
   data-dojo-id assigns widget into global namespace, so that you can access the fragment directly.

**data-dojo-type:**
   The most common way the declarative syntax is used is to instantiate widgets. The way this is accomplished is by adding a special attribute to your markup.In this example dataGrid widget and JsonRest widget have been instantiated.

**data-dojo-props:**
  Custom widget parameters are put into the data-dojo-props field. In this example the JsonRest widget is customized by targeting to data store(data.json) and dataGrid widget is customized by structure, store and pagination. structure is nothing but the layout which contains array of input, store contains global namespace and pagination is the records Per Page to be displayed.

**Layout array in detail:**
  In dataGrid widget, layout consist of an `label, field, widgetType, widetLayout and getWidgetParams`.

   **Label:**
   Label is nothing but the label given to an headerCell.
   
   **Field:**
   Field are the key words for mapping of the columns. For example here field consist of an 'id' it means whole column value is mapped from data store using key word 'id'.

  **widgetType:**
  WidgetType is the type of widget to be loaded. For example here button widget is loaded. If widgetType is mentioned then we don't need to mention about field because widgetype itself will take care of mapping.

  **widgetLayout:**
  WidgetLayout consists of parameter of widgets. For example button widget as two parameter label and  type. Label parameter consist of special character '@' it means that input to button label is taken from data store, if '@' is not mentioned then button label will be taken directly from the user file.

  **getWidgetParams:**
  getWidgetParams is an alternative method to read params, this method is used when user itself wants to take care of parameter. For example here the date is read directly through item and stored in variable params. Later params is returned back to function. 

  **Events:**
  An Event can be something the browser does, or something a user does. Often, when events happen, you may want to do something. For example button widget is loaded and when button is clicked you want to get pop out message saying button is clicked , which can be handled in events.
  