You can use your own images in a Learning Lab by uploading them to a folder `/assets/images`, one per Lab. Then reference the image in your Markdown file with a relative path, such as `![alt tab](assets/images/filename.png)`.

As for image file types, we prefer PNG but animated GIFs are also allowed. 

We've found that `asciinema` saves files in `.cast` and then you can use `asciicast2gif` within a Docker container to do the conversion to GIF.