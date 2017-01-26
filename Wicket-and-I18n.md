A good reference for I18n with wicket is in [Everything about Wicket internationalization](https://cwiki.apache.org/confluence/display/WICKET/Everything+about+Wicket+internationalization). For validation on forms follow this [link](https://cwiki.apache.org/confluence/display/WICKET/Form+validation+messages).

# Custom error messages

Since Wicket 6 you cabn set up in the properties file with the value of the 'wicket:id' appended by the  'Required'.

Here is an example:

java class =>
```
	...
		final IModel<Integer> number = new Model<>();				
		panel.add(new TextField<Integer>("number", number));
		
```

htmp file =>	
```
	...
			<label wicket:for="number"><wicket:message key="label.number"/></label>
			<input type="text" wicket:id="number" /><br />
```
properties file =>
```
	...
label.number=Number
number.Required=We need this number 
```
The default value in the Application.properties in wicket-core are as follow:

Application.properties 
=>
```
	...
Required='${label}' is required.
IConverter=The value of '${label}' is not a valid ${type}.
```
So for custom messages you have to set the IConverter for the wicket component in the following manner:
```
	...
number.IConverter.Integer=We want only numbers no characters 
number.IConverter.int=We want only numbers no characters
```
The pattern is 'label.IConverter.type' where 'label' represents the 'wicket:id' of the wicket component and 'type' the model type of the wicket component. 

