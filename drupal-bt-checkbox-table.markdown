# Problem
Drupal Bootstrap theme display messed up table when table only have check-boxes. For example, try view the permission table in Bootstrap based theme.  
This issue can also reproduced with `webform` module. Create a new _webform_ content with at least one component of type _Grid_. Add at least 3 options and 3 questions.

_Example of Bootstrap Table Issue_
![Drupal_Bootstrap_checkbox_table_issue](http://dev-server/open-source/opensourcewiki/uploads/e439dd5bc332e76d9801fda7fa10e601/Drupal_Bootstrap_checkbox_table_issue.png)

# Proposed Solution
The problem occurs because Drupal adds class `checkbox` to the `td` and `th` tags. Default bootstrap css rules for `.checkbox` is
```CSS
.radio, .checkbox {
    position: relative;
    display: block;
    min-height: 20px;
    margin-top: 10px;
    margin-bottom: 10px;
}
```

The problem occurs because the two properties `position` and `display`.
To solve the probme you can use the following css rule:
```CSS
td.checkbox, th.checkbox {
    position: static;
    display: table-cell;
    text-align: center;
}
```

`text-align` property is used because usually the _checkbox_ label is hidden.

_Final Result_
![Drupal_Bootstrap_checkbox_table_fixed](http://dev-server/open-source/opensourcewiki/uploads/3a3020500077e80c41d0828285f6bce9/Drupal_Bootstrap_checkbox_table_fixed.png)
