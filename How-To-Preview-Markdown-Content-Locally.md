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
1. In the root of the repository, run:
   ```
   $ make preview
   ```
1. Open a browser window with the URL: `http://localhost:9000`.
1. Click a folder to find the Markdown file you want to preview.
1. When you are done previewing, type `Ctrl+C` to stop running the Docker container.