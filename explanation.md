**Part 1: How the Application Works**
* Frontend (index.html): An HTML form uses enctype="multipart/form-data" to securely upload a binary image file.

* Backend (index.js): A Node.js/Express server receives the upload request.

* Middleware (Multer): Multer intercepts the file. By using memoryStorage(), it holds the image in the server's RAM as a buffer instead of saving it to a disk.

* Cloud Vision API: The server sends this RAM buffer to Google's machine learning models, which return a JSON list of detected labels.

* Response: The Node.js server dynamically generates a new HTML page displaying the labels and sends it back to the browser.

**Part 2: Deployment to Google App Engine (GAE)**
* Configuration (app.yaml): Instructs GAE to provision a serverless container running Node.js 20.

* Deployment Command (gcloud app deploy): Zips your code (ignoring local node_modules) and uploads it to Google Cloud.

* Cloud Build & npm ci: Google installs dependencies using npm ci (Clean Install) for strict reliability. This requires your package.json and package-lock.json to be perfectly synchronized.

* Execution: GAE runs your "start" script (node index.js), injecting a dynamic port (process.env.PORT) to route web traffic.

* Serverless Constraint: GAE Standard instances have a read-only, ephemeral file system. Because we configured Multer to use memory storage, we successfully bypassed the file system entirely, making the app cloud-native.