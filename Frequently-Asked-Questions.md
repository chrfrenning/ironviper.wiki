#### Where does the name come from?
A codename generator I found on Google.

#### Why are you not resizing images using Azure Functions?
There are many samples out there that demonstrates photo galleries using blob store, events, and an Azure Function to create thumbnails. Why not take this approach?

1. We need support for all types of RAW files (and possibly other files in the future) - libraries for this is plentiful on Linux and with some legacy components, easy to package with Docker containers
1. There is a memory limitation on Azure Functions, we need to have sufficient memory to process really large files (and may need 2 x the raw image size for some transforms. Consider 150MP cameras!