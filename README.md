1. Service models
Streamlit Community Cloud is PaaS: you bring the code, it provides the runtime, servers and URL. GitHub is SaaS: a finished application you use in
the browser

2. Jobs you 2did not do
Any two: buy or rent a server, install the OS, install Python, configure a web server, open firewall ports, get a domain/URL, patch software

3. Why requirements.txt?
The platform builds a fresh environment for your app. requirements.txt tells it which packages (streamlit, pandas, matplotlib) to install; without it
the app fails with ModuleNotFoundError.


 1. Image vs container
An image is a read-only template (app + libraries); a container is a running, isolated instance of an image.

 2. Why smaller and faster?
Containers share the host’s OS kernel and carry only the app and its libraries; a VM boots a whole guest OS.

 3. Where next?
Any machine with Docker: your laptop, an OpenStack or EC2 VM, or a managed service like Amazon ECS or Google Cloud Run (after pushing it to 
a registry)
