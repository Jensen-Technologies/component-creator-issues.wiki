A basic functional component can be created in three simple steps: 
1) Create a new component
2) Create tables
3) Create fields
  

**Step 1: Create a new component**  
Click on "+ New component" on your dashboard to create a new component you have to . You will be led to a page with multiple fields. Most of the fields are filled in automatically. 

Give your component a name. The name should not contain any spaces or special characters and should be added after com_. The display name will be filled in automatically based on your component name. 

Give your component a description and save it. 
  

**Step 2: Create a new table**  
Within your component, create a new table. On the left side you can give your table a name. The table name should be plural. Our system is configured to automatically fill in the view names on the right side of the page based onthe table name. Make sure to check the view names, as not all plural and singular forms follow the same rules. 

For a basic component there is no need to change the default settings. 

The last thing you want to do before saving your component is selecting "Add a list view in the frontend". This allows you to make the component visible on the frontend of your site. 

Save your table. 
  

**Step 3. Create a new field**  
Joomla! Component Creator automatically creates a set of basic fields for your component, such as ID, ordering, state, and more. You can create your own fields by clicking on "+New field". Give your field a namne and select a field type. Most fields will be filled in automatically again. For a basic component, the blank fields can ofteb ne left blank unless you need to add specific values (e.g. when you have selected checkboxes, list, or radio buttons as field type). 

You can make a field dependent on another field, you can make them unique and you can make them required. **Do not** select "make field dependent" and "make field required" at the same time. 

Lastly, you have the option to show the field on list view and you can decide if you want to include this field in text based searches. For some field types, it also allows you to have a filter added based on this field. 
  
  
  
You can extend the component by adding multiple tables and [linking the tables](https://github.com/Jensen-Technologies/jcc/wiki/Linking-Tables) to each other. Component Creator also allows you to copy fields, tables and even full components. 