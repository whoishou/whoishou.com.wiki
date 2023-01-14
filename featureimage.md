Had issues figuring out how to load external images for featured images, everyone seemed to be loading these locally which I'm avoiding as all assets are on S3 and served via CDN.

Simply add this to the front matter at the top of a post (this is the section surrounded by ---
`---`
featuredImage: "url"
featuredImagePreview: "url"
`---`

for example
`---`
title: "Hello"
date: 2022-12-20T10:08:15+02:00
draft: false
categories: [blog]
tags: [test]
featuredImage: "https://assets.whoishou.com/decode.png"
featuredImagePreview: "https://assets.whoishou.com/gear-bench.jpg"
`---`
featuredImage will be displayed in the post itself
![image](https://user-images.githubusercontent.com/39599678/212498484-52486d56-a6e4-490f-84be-8072ef47fa94.png)

featuredImagePreview will be seen on the home page prior to going to the specific blog post 
![image](https://user-images.githubusercontent.com/39599678/212498509-7acb7a77-4471-44fd-a9e8-f1765942cfb3.png)


If you dont have featuredImagePreview defined, it will use featuredImage for both
If you only have featuredImagePreview then you will see it on the home page but not in the post itself.

Still working out what dimensions this functionality uses as it seems to crop images
--
Update:
Tried resizing height to 840 but it looks the same
![image](https://user-images.githubusercontent.com/39599678/212499451-bad94912-1c44-4251-abee-5ea2811bb774.png)
should dig into the css to see how its reformating the images
