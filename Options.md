## Multi-select or single-select
If you don't want the user to be able to select more than one file, you can change the dialog mode to single select by setting the `multiple` option to false:

    var fileUploader = new qq.FileUploader({
        multiple: false
    });

## Template for upload control
You can customize the templates that is used in the upload control via
`template` and `fileTemplate`. 

    var fileUploader = new qq.FileUploader({
        template: '<some markup>'
    });

If you want the template to be in the markup you can create a script-tag and put the content there, then you can load the content via JavaScript. Example:

Markup: 

    <script id="file-uploader-template" type="text/x-file-uploader">
        <your markup>
    </script>


JavaScript (in this example we are using jQuery):

    var fileUploader = new qq.FileUploader({
        template: $("#file-uploader-template").html()
    });

The default template is:

    template: '<div class="qq-uploader">' +
                  '<div class="qq-upload-drop-area"><span>Drop files here to upload</span></div>' +
                  '<div class="qq-upload-button">Upload a file</div>' +
                  '<ul class="qq-upload-list"></ul>' +
              '</div>'

Remember to change the classes option if you want to change the CSS class names.

## CSS naming and classes

