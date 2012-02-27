https://github.com/jnicklas/carrierwave/wiki/How-to%3A-Upload-from-a-string-in-Rails-3 https://groups.google.com/forum/#!topic/carrierwave/KBn2WmrwRAs

The syntax looks like this and works like a charm:

    file = CarrierwaveStringIO.new(params[:qqfile], request.raw_post)

You can use pretty [rack-raw-upload](https://github.com/newbamboo/rack-raw-upload) gem for extract file from ajax request as standart rails file (params[:file]), for fix IE problems 

     params[:file] ||= params[:qqfile]
