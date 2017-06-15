## 1. Feature-Detect Rather Than Browser-Detect
	Some code is written to detect browser versions and to take different action based on the user agent being used. This, in general, is a very bad practice. Any code which even looks at the global "navigator" object is suspect. The better approach is to use feature detection. That is, before using any advanced feature that an older browser may not support, check to see if the function or property exists first, then use it. Example
    if (document.getElementById) {
            var element = document.getElementById('MyId');
         }
    else {
            alert('Your browser lacks the capabilities required to run this script!');
         }
	 
## 2. Use Square Bracket Notation
	When accessing object properties that are determined at run-time or which contain characters not compatible with dot notation, use square bracket notation. Objects properties in JavaScript can be accessed primarily in two ways: Dot notation and Square bracket notation.
        **Dot notation**
        MyObject.property
        
 
        **Square bracket notation**
        MyObject["property"]

	 
	With dot notation, the property name is hard-coded and cannot be changed at run-time. With bracket notation, the property name is a string which is evaluated to resolve the property name. The string can be hard-coded, or a variable, or even a function call which returns a string property name.

	 
	If a property name is being generated at run-time, the bracket notation is required. For example, if you have properties "value1", "value2", and "value3", and want to access the property using a variable i=2:

        **This Will Work**
        MyObject["value"+i]
	 
        **This Will Not**
        MyObject.value+i

	 
Also, in some server-side environments (PHP, Struts, etc.) form field names are appended with [] to denote that the form field should be treated as an array on the server-side. However, referencing a field name containing [] using dot notation will not work because [] is the syntax for reference a JavaScript array. So, square bracket notation is required.

        **This Will Work**
        formref.elements["name[]"]
         
        **This Will Not**
        formref.elements.name[]

	So, while document["getElementById"]() is perfectly valid using square bracket notation, is the preferred syntax because getElementById is a standard property of the document object as defined in the DOM specifications. 
	 
## 3. Avoid 'eval'
	The eval() function in JavaScript is a way to run arbitrary code at run-time. In almost all cases, eval should never be used. If it exists in your page, there is almost always a more correct way to accomplish what you are doing.g
## 4. Improper use of eval opens up your code for injection attacks
## 5. Debugging can be more challenging (no line numbers, etc.)
## 6. eval'd code executes more slowly (no opportunity to compile/cache eval'd code)
	 
    **Good practice**
        document[variableName].style.color= 'red';
	 
    **Bad practice**
        eval('document.'+variableName+'.style.color= "red"');
	 
## 7. Reference Forms and Form Elements Correctly
	All forms in an HTML form should have a name attribute. For XHTML documents, the name attribute is not required and instead the form tag should have an id attribute and should be referenced using document.getElementById(). Referencing forms using indexes, such as document.forms[0] is a bad practice in almost all cases. Some browsers make the form available as a property of the document itself using its name. This is not reliable and shouldn't be used.

      **Correct Reference to Form **
	
            document.forms["formname"].elements["inputname"]
	 
      **Bad Practice**
            document.formname.inputname

	If you will be referencing multiple form elements within a function, it's best to make a reference to the form object first and store it in a variable. This avoids multiple lookups to resolve the form object reference.

             var formElements = document.forms["mainForm"].elements;
             formElements["input1"].value="a";
             formElements["input2"].value="b";

	 
	When validating an input field using onChange or similar event handlers, it is always a good idea to pass a reference to the input element itself into the function. Every input element within a form has a reference to the form object that it is contained in.

      **Example:**
                <input type="text" name="address" onChange="validate(this)">
                 
                function validate(input_obj) {
                // Get a reference to the form which contains this element
                var theform = input_obj.form;
                // Now you can check other inputs in the same form without
                // hard-coding a reference to the form itself
                if (theform.elements["city"].value=="") {
                     alert("Error");
                }}


	By passing a reference to the form element and accessing its form property, you can write a function which does not contain a hard reference to any specific form name on the page. 
 

	 
## 8. Avoid 'with'
	The 'with' statement in JavaScript inserts an object at the front scope chain, so any property/variable references will first try to be resolved against the object. 
       **Example:**
                with (document.forms["mainForm"].elements) {
                   input1.value = "junk";
                   input2.value = "junk";
                }


	The problem is that the programmer has no way to verify that input1 or input2 are actually being resolved as properties of the form elements array. It is checked first for properties with these names, but if they aren't found then it continues to search up the scope chain. Eventually, it reaches the global object where it tries to treat "input1" and "input2" as global variables and tries to set their "value" properties, which result in an error.


        Instead, create a reference to the reused object and use it to resolve references.
        Using a Reference Instead
	**Example:**
                var elements = document.forms["mainForm"].elements;
                elements.input1.value = "junk";
                elements.input2.value = "junk";
	 
## 9. Use The Unary + Operator To TypeConvert To Number
	In JavaScript, the + operator is used for both addition and concatenation. This can cause problems when adding up form field values, for example, since JavaScript is a non-typed language. Form field values will be treated as strings, and if you + them together, JavaScript will treat it as concatenation instead of addition.
	**Problematic Example**
		<form name="myform" action="[url]">
		<input type="text" name="val1" value="1">
		<input type="text" name="val2" value="2">
		</form>
	 
		function total() {
			var theform = document.forms["myform"];
			var total = theform.elements["val1"].value + theform.elements["val2"].value;
			alert(total); // This will alert "12", but what you wanted was 3!
		}
	To fix this problem, JavaScript needs a hint to tell it to treat the values as numbers, rather than strings. You can use the unary + operator to convert the string value into a number. Prefixing a variable or expression with + will force it to evaluate as a number, which can then be successfully used in a math operation.
	**Fixed Example**
		function total() {
			var theform = document.forms["myform"];
			var total = (+theform.elements["val1"].value) + (+theform.elements["val2"].value);
			alert(total); // This will alert 3
		}
	 
## 10. Avoid document.all
	document.all was introduced by Microsoft in IE and is not a standard JavaScript DOM feature. Although many newer browsers do support it to try to support poorly-written scripts that depend on it, many browsers do not.
	 
	There is never a reason to use document.all in JavaScript except as a fallback case when other methods are not supported and very early IE support (<5.0) is required. You should never use document.all support as a way to determine if the browser is IE, since other browsers also now support it.
	Only Use document.all as a last resort
	**Example:**
		if (document.getElementById) {
			var obj = document.getElementById("myId");
		}
		else if (document.all) {
			var obj = document.all("myId");
		}
	 
	Some rules for using document.all are:
	    Always try other standard methods first
	    Only fall back to using document.all as a last resort
	    Only use it if you need to support IE versions earlier than 5.0
	    Always check that it is supported with "if (document.all) { }" around the block where you use it


@www.DigiPlusIT.com