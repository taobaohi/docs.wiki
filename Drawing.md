```c#
        public static MemoryStream Thumbnail(string remoteUri)
        {
            WebClient myWebClient = new WebClient();
            byte[] myDataBuffer = myWebClient.DownloadData(remoteUri + "?x-oss-process=style/sis6_22-26");
            return new MemoryStream(myDataBuffer);
        }
```