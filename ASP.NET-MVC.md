One way of handling the upload:

    public class UploadController : Controller
    {
        [HttpPost]
        public ActionResult UploadPostalCodes(string qqfile) // plus if you have added some other parameters
        {
            // To handle differences in FireFox/Chrome/Safari/Opera
            Stream stream = Request.Files.Count > 0 ? Request.Files[0].InputStream : Request.InputStream;

            TextReader textReader = new StreamReader(stream);
            string line;
            while ((line = textReader.ReadLine()) != null)
            {
                // Yeah
            }
        }
    }