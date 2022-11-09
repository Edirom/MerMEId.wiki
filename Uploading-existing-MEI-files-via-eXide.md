At present, there is no dedicate upload facility within MerMEId itself, so we have to resort to native eXist capabilities to upload existing MEI files (from a local file system) to the MerMEId.
eXist offers various ways of doing so (e.g. REST, WebDAV), here we will focus on doing so via eXide. 

This HowTo assumes that you started a fresh Docker container as explained in the [Readme](https://github.com/Edirom/MerMEId#how-to-use-this-docker-image) and can access the MerMEId at `http://localhost:8080`.

1. Open eXide at `http://localhost:8080/apps/eXide/index.html`
2. In the top menu click on "Login" and enter your credentials (user: mermeid, pw: mermeid). 
3. In the top menu click on "File" and then on "Manage". This should bring up the "DB Manager" in a window. 
<img width="831" alt="Bildschirmfoto 2022-11-09 um 09 24 17" src="https://user-images.githubusercontent.com/2247936/200778227-ebf7631a-04f7-4b75-84c9-facfdf60dd5d.png">

4. In the DB Manager navigate to `apps/mermeid-data` and click the "Upload files" button.
<img width="663" alt="Bildschirmfoto 2022-11-09 um 09 25 29" src="https://user-images.githubusercontent.com/2247936/200778281-c08f5591-0a22-47d5-9622-f850dc3ccc01.png">

5. Simply drag the files from your local file system unto the drop zone or use the dedicated buttons "Upload Directory" or "Upload Files" to bring up a file dialog. Warning: If you upload only a small number of files, you might not see any feedback because the upload is handled too quickly and no history is kept.
<img width="660" alt="Bildschirmfoto 2022-11-09 um 09 29 53" src="https://user-images.githubusercontent.com/2247936/200778689-6b1f9818-329a-4b13-b68d-4f40c74552f7.png">


6. Click on "Close" to close the DB Manager and head over to `http://localhost:8080/modules/list_files.xq` to view your newly uploaded files. If the page was already opened, a reload might be necessary to display the new files.

