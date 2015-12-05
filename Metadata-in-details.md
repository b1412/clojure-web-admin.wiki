
## Usage
The project provides features based on metadata.Basicly, build-in metadata in database (e.g.,column-name,type-name
,nullable,etc.) are already used,you can also add some extra metadata  in comment which the project already provided.(e.g.,searchable,search-op,exportable,etc.).

Create a new table in database,design database schema and add extra metadata info in  comments.


The following types of metadeta  are supported out of the box:


### nullable
It is a built-in metadata.
The defaule value of nullable is 1.
If a column is set to not null. The value of nullable would be 0.
When the value is 0,it would add a validate rule to avoid null input.

See more details in Validation


### column-name
It is a build-in metadata.
The value of column-name would determine the value of label  in a form or search-box.

### column-def
It is a build-in metadata.
The value of column-name would give a default value to an input element when create an entity.

### type-name
It is a build-in metadata.
The value of column-name would determine how to render the column in a form or search-box.

See mor details in Forms.

### decimal-digits
It is a build-in metadata.
The defaule value is 0 and has no effects.
When set the column-name to 'decimal' and give it precision (e.g. decimal(5.2) ),
decimal-digits is the number after the dot.
It would give a formatter rule in form input element.
```
[:input.form-control
  {:field :numeric :fmt "%.2f"}]
```

### searchable
It is an extra metadata.
When searchable is set to 1, the column would be a search condition in search-box.

### search-op
It is an extra metadata.
Search operation.
Make most use of korma`s search operations,but recently only support some of them.

Available search operation
[=, like, and, or, >, <, >=, <=, in, not-in, not, not=, between]

### exportable
It is an extra metadata.
When exportable is set to 1,the column would be export in the excel.


### lookup-table
It is an extra metadata.
When column-name is 'select',this metadate should be specified.
The value represents the logic associative table.

### lookup-label
It is an extra metadata.
When column-name is 'select',this metadate should be specified.
The value represents the column in logic associative table which would display in dropdown selections in form.

### reserved
It is an extra metadata.
The column can not be insert/update by users.

### hidden-in-grid
It is an extra metadata, not shown in data grid.

### hidden-in-form
It is an extra metadata, not shown in New/Edit form.

### truncatable
It is an extra metadata, short the original value in DB.

### chart-label
It is an extra metadata, specify the x-axis of bar chart

### chart-value
It is an extra metadata, specified the y-axis of bar chart
