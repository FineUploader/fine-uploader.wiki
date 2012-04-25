Hello everyone, this contribution is made to provide some help on file uploads using a nice tool i found on GitHub site. Please refer to author's site if you want to know more about the tool: [http://github.com/valums/file-uploader](http://github.com/valums/file-uploader "http://github.com/valums/file-uploader")

The full yii project is attached, so download it, uncompress it under your projects root, and test it.

Downloads
------------------
[Download Yii Project Fileuploader](http://www.websoftfactory.com/mail/help/yii-project-using-fileuploader-demo.zip "Demo Project Fileuploader")


[Download Minimal Resources for FileUploader](http://www.websoftfactory.com/mail/help/minimal-resources-for-fileupload.zip "Minimal Resources for Fileuploader")

Screenshots
------------

![Fileuploader Screenshot 1](http://www.websoftfactory.com/mail/help/fileuploader-screenshot-1.png "After upload an image")

![After validation fails](http://www.websoftfactory.com/mail/help/fileuploader-screenshot-2.png "In this demo the user -MUST- upload a file,")


How to use File Uploads
------------------


### Required files for your own project.



**QQFileUploader.php,  QQUploadedFileForm.php, QQUploadedFileXhr.php**
This 3 components are required in /protected/components/  folder. this files provides you the functionality.

**fileuploader.css, fileuploader.js, loading.gif**
This 3 files are required on the view. Put them in any place accesible by your view.
	
**jquery-1.7.1.min.js**
Jquery is required, i provide this version (1.7.1) but you can use any version from 1.4 to upper.

~~~
[html]
	<!-- put this code on HEAD: qq fileupload begin -->
	<script src="fileupload/jquery-1.7.1.min.js"></script>
	<script src="fileupload/fileuploader.js"></script>
	<link rel="stylesheet" type="text/css" href="fileupload/fileuploader.css" />
	<!-- qq fileupload end -->
~~~

	you must test that all files are accesible when browser loads the layout.


### Using the file uploader

Suppouse that your customer is required to upload her/his photograph on the contact form (the contact form is provided with yii startup project), then, let your customer uploads it's photograph and validates that he/her perform this step, if don't, display an error and don't process the request. 

This demo works using AJAX and JQUERY, but dont worry, is very easy to understand and the performance is good, the image loads and refresh without reload the browser, so a nice visual effect is provided to your customer.

Please consider the MVC, -please use the MVC- don't put pieces of code in every place you like, because when you came back in 6 months later, then nither you could understand your own code.

### FIRST:  THE MODEL.

add this attributes to ContactForm model:	

~~~
[php]
public $yourphoto;		// holds the full filename and path of your uploaded file
public $yourphoto_filename;	// holds on the filename, for differents pruposes of your business
public $yourphoto_mimetype;	// holds the MIME TYPE, required when you work with images
~~~
	
define some rules to ensure your customer put his/her photo on the form:
~~~
[php]
array('yourphoto', 'check_for_uploaded_filename'),	// this will validate and pass the current file onto yourphoto attribute
array('yourphoto', 'required'),				// this will mark 'yourphoto' as required in your form
~~~
add a label:
~~~
[php]
public function attributeLabels()
	{
		return array(
			'verifyCode'=>'Verification Code',
			'yourphoto'=>'Your Photograph:',		// a simple label for your form
		);	
	}
~~~

	
add this static functions to ContactForm:



~~~
[php]
	/* the prupose of this method is to cleanup the uploaded photo, in order to start-from-zero.
	   this method will set to null all the session variables
	*/
	public static function clearUploadedFile()
	{
		self::saveUploadedFile(null,null,null);
	}
	/* this method will pass the current uploaded file info onto the session variables.
	   we put this code here to avoid the sessions be located in any place.
		
 	   note that your controller will call this method to store the variables previously setted by your uploadfile component.
	*/
	public static function saveUploadedFile($fullpath,$filename,$mimetype){
		$s = new CHttpSession();
		$s->open();
		$s['yourphoto'] = $fullpath;
		$s['yourphoto_filename'] = $filename;
		$s['yourphoto_mimetype'] = $mimetype;
		$s->close();
	}
~~~

Adds your multi-prupose validator:
	


~~~
[php]
	// this is the validator referenced on rules() for the attribute: 'yourphoto'
	// it has 3 pruposes:
	//
	//   1-important: it will pass the session variables previously loaded by controller, onto this model.
	//   2-important: serve as validator to ensure that the attribute was setted.
	//   3-as boolean: inform as boolean function if image is present or not.
	public function check_for_uploaded_filename($at="",$p="")
	{
	    // read the variables
	    //
		$s = new CHttpSession();
		$s->open();
		$this->yourphoto = $s['yourphoto'];
		$this->yourphoto_filename = $s['yourphoto_filename'];
		$this->yourphoto_mimetype = $s['yourphoto_mime'];
		$s->close();

		// check for valid file
		if(filesize($this->yourphoto) > 0){
			// correct
			return true;
		}
		else{
			$this->addError($at,"Please upload your photograph");
		}
		return false;
	}
~~~

Your image displayer:



~~~
[php]
	// an image displayer.
	// it will echo the referenced image directly to browser, so an image tag <img> will use this content to display the current image.
	//
	public static function echoUploadedImage()
	{
		// because this demo, we load again the model with current session values
		$model = new ContactForm();
		if($model->check_for_uploaded_filename()){
			header("Content-type: {$model->yourphoto_mimetype}");
			readfile($model->yourphoto);
		}
		else{
			header("Content-type: image/jpeg");
			readfile('images/no-photo.jpg');
		}
	}
~~~
	

	
### SECOND:  THE CONTROLLER

**actionContactFormUploadYourPhoto**. This action will be called by the uploader component to send the file to your system. you catch the image, validates, specify some limitations, and store the path into session variables using the provided ContactForm static functions.
			
**the main process is**  Your fileuploader javascript component calls this action and send the file to it. The action store the file in a location specified by you then connects to your model via session variables. This is needed to provide a demostration only, you can use as a separated process or as you like. 

Always remember that the main process only store an image in an specific place, no more, the model is your own business.

~~~
[php]
	public function actionContactFormUploadYourPhoto()
	{
		// this session is only for demo pruposes
		// is needed to inform to your ContactForm model that the file is uploaded
		//
		ContactForm::clearUploadedFile();

		// basic configuration
		$allowedExtensions = array("jpeg","jpg","gif","png");
		$sizeLimit = 2 * 1024 * 1024;
		$your_upload_dir = 'assets/uploads/';  // REMEMBER TO FINISH  WITH '/'

		// ensure that assets/uploads is writable
		@mkdir($your_upload_dir);


		// build the uploader
		$uploader = new qqFileUploader($allowedExtensions, $sizeLimit);

		// handle the upload:
		//  This provided variables are set by: QQFileUploader.php
		//
		//  success:  true or false
		//	filename: file name only
		//	size: size in bytes
		//	ext: your file extension
		//	path: were the file is located -now-
		//	fullpath: the full path of the uploaded file
		//
		$result = $uploader->handleUpload($your_upload_dir);
		// review results
		if(isset($result['success']))
			if($result['success']==true)
			{
				// to know the mime type:
				$imageinfo = getimagesize($result['fullpath']);
				$mimetype = $imageinfo['mime']; // it is important when you work with images

				ContactForm::saveUploadedFile($result['fullpath'],$result['filename'],$mimetype);
			}
			else{
				// manage your error here
			}
		// return the result to uploader, in order to get the script done.
		echo htmlspecialchars(CJSON::encode($result), ENT_NOQUOTES);
	}
~~~

**actionContactFormUploadYourPhotoViewer**. this action will serve as an image viewer.
example usage:  
~~~
[html]
<img src='index.php?r=site/ContactFormUploadYourPhotoViewer'>
~~~

when IMG loads, it receive the binary data of that image with the MIME TYPE provided. this method only retrieves the previously image stored in the session variables, with a previous call to action ContactFormUploadYourPhoto, if no image is present, then a default image will be shown.  

the basic algorith is:

1. Call static ContactForm::echoUploadedImage()
2. ContactForm creates a new empty model
3. The ContactForm.yourphoto attribute will be loaded from previously session variable
4. If file_exist(ContactForm.yourphoto) then send bytes of this file in a mime type previously stored. if dont, send the default image.

~~~
[php]
	public function actionContactFormUploadYourPhotoViewer() {
		ContactForm::echoUploadedImage();
	}
~~~


### THIRD:  THE VIEW (Your views/site/contact.php form)

Please, let style it first. (required only for look&feel reasons)
~~~
[css]
<style>
	div.myphotodemo {
		clear:both;
		width: 50%;
		margin-top: 5px;
		margin-bottom: 5px;
		border: 1px dotted gray;
		padding: 10px;
		background-color: rgb(220,240,255);
		overflow: auto;
	}
	div.myphotodemo img {
		float: right;
		border: 4px solid white;
		border-radius: 10px;
		box-shadow: 3px 3px 7px #888;
		max-width: 150px;
		max-height: 200px;
	}
</style>
~~~

insert a form field that show your label, and put an IMAGE TAG that will receive the uploaded image, and finally an error text box:

~~~
[html]
<div class="row myphotodemo" >
		<?php echo $form->labelEx($model,'yourphoto'); ?>
		<img id='yourphotoviewer'>				<!-- this IMG will hold your image -->
		<?php echo $form->error($model,'yourphoto'); ?>
		<div id='myuploader'></div>				<!-- this div will hold the uploader -->
</div>
~~~

insert the required code at bottom of your contact.php or anyplace you best consider:



~~~
[javascript]
<script>
// put your actions path in a clear place
//
var actionForUpload = 'index.php?r=site/contactFormUploadYourPhoto';
var actionForView 	= "index.php?r=site/ContactFormUploadYourPhotoViewer";

/* a nocache function, that will add a '&nocache=9182981928' to the URL this 
 * is required because IE or some other browser will not display the image 
 * refresh if the URL is the same until cache clean will be performed. 
 * 
 */ 
function nocache() {
	var dateObject = new Date();
	var uuid = dateObject.getTime();
	return "&nocache="+uuid;
}

/* this function will reload the IMG tag, so it receive the new image located 
 * in your system please note the use of nocache() and the timer.  this is 
 * required too because some browser dont change the image without this code 
 * $('#yourphotoviewer') is your instance of: <img id='yourphotoviewer'>
*/
function refreshPhoto(){
	$('#yourphotoviewer').attr('src','');
	setTimeout(function(){
		$('#yourphotoviewer').attr('src',actionForView+nocache());
	},100);
}
/* FINALLY...YES...THE UPLOADER ITSELF  (do you like MVC ?... this is MVC..
 * things that you think to insert at first place are used on final)
 */
var uploader = new qq.FileUploader({
	// dont use jquery selector here, use as this example does.
    element: document.getElementById('myuploader'),
    // your upload action, were this tool will put your file
    action: actionForUpload+nocache(),			
    debug: false,
    onComplete: function(id, fileName, responseJSON){
    	// we notify the image to be refreshed because new data is ready 
    	// on server
	    refreshPhoto();				
    },
    onCancel: function(id, fileName){
    },
    showMessage: function(m){
    	alert("ERROR:\n"+m);
    }
});
//start showing the default image or...the last stored image.
refreshPhoto();						

</script>
~~~


**Hope it helps you.**

_Christian Salazar_
- [http://www.websoftfactory.com](http://www.websoftfactory.com "http://www.websoftfactory.com")
- [http://www.realtimeonlinedesigner.com](http://www.realtimeonlinedesigner.com "http://www.realtimeonlinedesigner.com")
- [http://www.technologywarehouses.com](http://www.technologywarehouses.com "http://www.technologywarehouses.com")
- [http://trucosdeprogramacionmovil.blogspot.com](http://trucosdeprogramacionmovil.blogspot.com "http://trucosdeprogramacionmovil.blogspot.com")
