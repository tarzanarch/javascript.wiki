# Introduction
This document serves to describe a basic framework of organisation for JavaScript(JS) code when creating new modules for GetMyBoat. The proposed structure is emulates a Module-View-Controller (MVC) pattern which complements the underlying framework of the whole system. 

Overall this serves to streamline JavaScript UI code into a set of logical chunks that can be understood by all team members and allows for cleaner code structure, better maintainability and documentation. 

This complements GetMyBoat's Javascript Style Guide so all sample code below should adhere to the standards described in the style guide. 

# The top level structure
From a birds-eye view, a sample folder structure can be formatted as follows:
```
/public_html
	/js
		/module_folder_name
			/sub_module_folder_name1
				/app
					api.js
					controller.js
					view.js
				/lib
					helper_file_1.js
					library_1.js
				loader.js
			/sub_module_folder_name2
				/app
					api.js
					controller.js
					view.js
				/lib
					helper_file_1.js
					library_1.js
				loader.js
```
As described on the sample above, the folder structure is broken down into multiple folders and files. The two uppermost folders are described as follows:

**module_folder_name** - this corresponds to the top level module folder name which describes the business logic being addressed by this particular JavaScript code. An example of this would be: /payments.

**sub_module_folder_name** - this corresponds to the sub unit of business logic being address by this particular JavaScript code. An example of this would be: /payments/checkout. This is optional though and can be omitted if no sub modules are required. 

The other folders and files are described in the following sections.

# The main logical units
Under each module and sub-module folder names are files and folders that correspond to an MVC architecture as shown below:
```
/app
	api.js
	controller.js
	view.js
/lib
loader.js
```
## loader.js
This file acts a JavaScript bootstrapper script. This ties in all the JS code into a single initialiser method call that is trigged after the document page has loaded (e.g. like a jQuery document.ready call). This is particularly useful for instances like defer loading scripts, initialising a page view etc. 

Here's a basic example of the script:
```
/**
 * Main loader script
 */

"use strict";

const Loader = {
	/**
	 * Initialize and load all JS methods/handlers
	 */
	initialize : function() {
		Controller.render();
	}
	
}.initialize();
```
Another more complex example illustrating defer loading of JS scripts:
```
/**
 * Main loader script
 */

"use strict";

const Loader = {
	
	/**
	 * Loads a javascript file to the document head after the document page has loaded.
	 *
	 * @param {string} url - the JavaScript file URL
	 * @param {function} callback - the callback function/method to call 
	 *			after the JS file has been loaded.
	 * @returns void
	 */
	load_js: function(url, callback) {
		 var script = document.createElement("script")
	    script.type = "text/javascript";
	
	    if (script.readyState){  //IE
	        script.onreadystatechange = function(){
	            if (script.readyState == "loaded" || script.readyState == "complete"){
	                script.onreadystatechange = null;
	                callback();
	            }
	        };
	    } else {  //Others
	        script.onload = function(){
	            callback();
	        };
	    }
	
	    script.src = url;
	    document.getElementsByTagName("head")[0].appendChild(script);
	},
	
	/**
	 * Initialize and load all JS methods/handlers
	 */
	initialize : function() {
		
		var self = this;
		
		// Render page after jCarousel has loaded
		self.load_js('/public_html/js/widgets/jquery.jcarousel.min.js', function() {
			Controller.render();		
		});
		
	}
	
}.initialize();
```

## /app directory