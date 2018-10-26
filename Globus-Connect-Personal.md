Globus Connect Personal (GCP) is a Globus application that you can run on your laptop which allows you to create a Globus Endpoint on your laptop so that you can transfer files between your laptop and another Globus endpoint (e.g. COSMIC<sup>2</sup> gateway).  There is a Globus Connect Server which allows multiple users to use the same endpoint.  Note, you can install GCP on a server but the endpoint cannot be used by more than 1 user; this is **not** a recommended installation since to allow multiple users to use the same endpoint, the Globus identity must be shared...a security no-no!

For more information about Globus Connect, goto [Globus documentation](https://www.globus.org/globus-connect)

To install GCP:
1. [Download software for your laptop](https://www.globus.org/globus-connect-personal)
1. Follow the instructions for your operating system

To use GCP with COSMIC<sup>2</sup>:
1. Start GCP
1. Login to [COSMIC2 Gateway](https://cosmic2.sdsc.edu:8443/gateway/)
1. Create a folder (if needed)
1. Go to the folder's "Data" sub-folder
1. Click on "Upload Data via Globus"
1. A new page appears and you should be able to select or see your endpoints
1. Make sure your source and destination endpoints are appropriate
1. Select the files and/or directories that you want to transfer
1. Click on the "Transfer" button at the bottom
1. You can now logout or do something else in the gateway
1. When transfer is completed (or if there is a problem), Globus will email you.