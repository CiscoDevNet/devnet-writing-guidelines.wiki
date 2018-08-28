## Preview Learning Lab Markdown locally

You can preview how the Markdown renders by using a pre-built Docker image. The `Makefile` in the root of the repository lets you run `make preview` to view the output HTML.

Makefile:
```
preview:
	docker run -p "9000:9000" -p "35729:35729" \
	-v $(CURDIR)/labs:/opt/labs \
	containers.cisco.com/asroach/learning-labs-previewer:latest
	open http://localhost:9000
```

1. Make sure you have Docker installed locally. If not, install Docker for your operating system.
   ```
   $ docker -v
   ```
1. Connect to Cisco VPN using AnyConnect, for example.
1. Open a Terminal window and change directories to the root of the repository.
1. Make sure that a `Makefile` like the one above is available in the repository. If it's not there, add it.
1. In the root of the repository, run:
   ```
   $ make preview
   ```
1. Open a browser window with the URL: `http://localhost:9000`.
1. Click a folder to find the Markdown file you want to preview.
1. When you are done previewing, type `Ctrl+C` to stop running the Docker container.

> Note: If you use `/posts/files/lab-id/assets/images/filename.png` references for images, they will preview correctly in the local previewer. However, we want to make the references `assets/images/filename.png` so that you can preview them on GitHub itself.