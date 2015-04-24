# DataGrid Widget

## Introduction
DataGrid can help make your data stand out to your readers. Basically a grid is a kind of mini spreadsheet, commonly used to display details on master-detail forms. This tutorial takes a specific table from a json file or from the test file example and display it on a DataGridView. The datagrid widget has been designed to reduce development time and to require no specific knowledge from develop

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

    <body>
    <div data-dojo-id="storeData" data-dojo-type="dojo/store/JsonRest" data-dojo-props='target:"./json   /data.json"'></div>
    <span data-dojo-type="weblabs/datagrid/dataGrid"
      data-dojo-props="structure:layout, store:storeData, pagination :{recordsPerPage:15,} "></span>
    </body>

In order to use a Dojo module or widget, you have to load the module with 'require(‘modulename’)' Layout is an array of structure which is the input to DataGrid Widget.

## Usage
DataGrid can be coded declaratively in HTML markup or programmatically in JavaScript. In programmatic the lifecycle of dojo as been followed. PostCreate is typically the workhorse of a widget. Widget gets rendered in postCreate function.

    postCreate: function () {
            this.inherited(arguments);
            this._setStructure(this.structure);
            this._setStore(this.store);
    },

In setStructure function, structure is passed as a parameter through which input to the Headercell of the Datagrid have been passed and setupHeaderCell function create the Headercell. 
    _setStructure: function (structure) {
            array.forEach(structure, this.setupHeaderCell, this);
        },
        setupHeaderCell: function (structure) {
            var headerCell = new HeaderCell(structure);
            domConstruct.place(headerCell.labelNode, this.viewsHeaderNode);
    },