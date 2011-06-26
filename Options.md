## Multi-select or single-select
If you don't want the user to be able to select more than one file, you can change the dialog mode to single select by setting the `multiple` option to false:

    var fileUploader = new qq.FileUploader({
        multiple: false
    });