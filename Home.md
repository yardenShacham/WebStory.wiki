# Web Story
### Web Story can be used in 2 different ways.
1. Using the default templates
2. Build your own templates

# Defaults Templates api
to start working with the defaults you just need to know those things:
1. template property need to be set undefined or null.
2. in each page need to provide 2 properties in the data object "header" and "content"
```
pageContainer: {
   cssSelector: "#btnTest",
   position: 'bottom'
},
template: undefined, //(undefined = default template),
data: {
  header: "header",
  content: "<h1>content</h1>"
}
```
3. the first page in the page array will be the welcome page modal and he will not contain a pageContainer
   the data object of the modal(welcome page) will conatin those porperties : "header" and "subHeader".
```
pageContainer: undefined, //(undefined = first welcome page
template: undefined, //(undefined = default template),
data: {
  header: "header",
  subHeader: "<h1>subHeader</h1>"
}
```
### For Example
##### Page
![tooptipex](https://user-images.githubusercontent.com/14190258/28558880-9f5f0bd4-711c-11e7-95f4-795ef413580f.PNG)

##### Welcome Page modal
![storymodalex](https://user-images.githubusercontent.com/14190258/28616108-1e2397f4-7204-11e7-8a81-4be3a31756be.PNG)

# Build your own template api
1. template will contain double brackets with the property name that you want to inject {{header}}
then you will need to provider in the data object those properies {header:"header"} the value can be string or html.
```
template: `<div>
              <h1>{{header}}</h1>
              <div>{{subHeader}}</div>
           </div>`,
data: {
  header: "header",
  subHeader: "<h3>this is subHeader</h3>"
}
```
2. there is 2 properties that will be inject auto without the data object that you can use then in your template:
* {{currentPageNumber}}
* {{totalPages}}
3. Ok, what's left is to get your template function, for that you will need to provide some classes
* start-story - will start the story use this class in you start page modal
* story-skip - will skip the story (on refresh it will start over)
* story-neverTell - depend on the checked propery on input type checkbox, will add or remove induction
if to see this tour anymore or not.(for custom checkbox he will check if he has isChecked attribute)
* story-back - will show the previous page
* story-next - will show the next page
* story-end - end the story (use it in your last page template)
### For Example
![storymodalclassesex](https://user-images.githubusercontent.com/14190258/28617947-20bfc1e8-720b-11e7-9765-89df92e43d9f.PNG)

# Common api

### Life Style Callbacks
web story come with 7 life style callback that you can plug into in settings object 
* preMoveNext
* preMoveBack
* preSkip
* onMoveNext
* onMoveBack
* onSkip
* afterEnding
```
 let webStory = new WebStory({
      getCurrentPageName: function () {
        return "test-page";
      },
      pages: [],
      lifeStyleCallbacks:{
        afterEnding:function(){
          conosle.log("tour is end");
        }
      }
   });
```
### Configuration
web story come configurationin object in the settings object.
```
 let webStory = new WebStory({
    getCurrentPageName: function () {
      return "test-page";
    },
    pages: [],
    configurationin:{
      renderTimeout:3000, // default 5000  here you can set how much time webStory need to wait to your elements to render
      isVisableMode:boolean // default true in case ture webStory will hide back option from user in the first page
                              in case false he will put disabled attribute 
                              (web story is search for this props only you use deafult template)
      isAutoScrolling:boolean // default true will scroll auto in case the tool tip is out of the screen                          
    }
   });
```
### WebStory Instance Api
* startStory(settings) - start your story get settings object 
* endStory() - end the story for example you can use it when user route from your page 
* neverTell() - set the current page to not start tour anymore
* removeNeverTell() - remove the induction of user to not see tour anymore (tour will start to appear of again)

