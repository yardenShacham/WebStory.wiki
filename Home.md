# Web Story
### Web Story can be used in 2 different ways.
1. Using the default templates
2. Build your own templates

# Defaults Templates api
to start working with the defaults you just need to know those things:
1. template property need to be set undefined or null.
2. in each page need to provider 2 properties in the data object "header" and "content"
```
pageContainer: {
   cssSelector: "#btnTest",
   position: 'bottom'
},
template: undefined, //(undefined = default template),
data: {
  header: "header",
  content: "content"
}
```
### For Example
![tooptipex](https://user-images.githubusercontent.com/14190258/28558880-9f5f0bd4-711c-11e7-95f4-795ef413580f.PNG)

# Build your own template api


# Common api