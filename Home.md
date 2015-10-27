
# Framework7 Features
- Supports iOS and Android Material Design as of Aug 1, 2015
- Easy familiar syntax for beginners

	- Includes own jQuery like framework for most common functions

        	  var $$ = Dom7; 
        	  $$('#search').addClass('hide');
	- Bootstrap like styles and grid layout
	
	- [Template7](http://www.idangero.us/template7/#.Vi-JRRCrSu4) - mobile first lightweight template engine (handlebars.js like syntax)
	
			<ul>		    
			{{#each this}}
		    	<li class="swipeout">
		    		<div class="swipeout-content">
		    			<a href='item.html?itemNum={{@index}}' class="item-link">            
		    		</div>	
		    		<div class="item-media">
		    			<img src="{{artwork}}" class="lazy">
		    		</div>
		    	</li>	
		    {{/each}}
		    </ul>
		    

		`$('.list').html(myTemplate(model));`
	
- Framework / JS Library Friendly 
	- Can be used with [React](https://github.com/philipshurpik/framework7-react-base), [Angular](https://github.com/valnub/Framework7-Pure-Angular-Template) and other templating engines like [Handlebars] (https://github.com/philipshurpik/Framework7-Contacts7-MVC)
	- No reliance on 3rd party frameworks
	
- Built in Navigation / View Stack Handling
	- A ***view*** is a stack with its own nav and toolbar and contains ***pages*** you navigate between.	
	- `mainView.router.load({url: 'list.html'}); `
	
- Page events 
	`myApp.onPageInit('list', function (page) {...})`
	
- Tons of pre-styled widgets/components 
	- Master/Detail Split Views
	- Search Bar with built-in filtering
	- Login screen
	- Popups
	- Pickers 
	- Panels (left/right with transition choices)
	- Photo Browser
	- Text messaging view
	- Numerous List choices (media list, contacts list, sortable list)
	- Swipeouts (swipe list item to delete etc)
	- Accordions
	- Preloaders (spinners)
	
- Fancy [swiper slider](http://www.idangero.us/framework7/docs/swiper.html#.Vi-0AhCrSu4)
	- Overflow, 3D, parallax options and more
	 	 	
- Grid System (like bootstrap)
    	
    	<div class="row">
            	<div class="col-50">50%</div>
            	<div class="col-50">50%</div>
        </div>    
    	
- Customizable
	- Themes (light & dark) / color schemes
	- [Numerous attributes](http://www.idangero.us/framework7/docs/init-app.html#.Vi9_mhCrSu4) to handle coding scenarios (i.e.: hide navbars and toolbars on scroll)
- Flexible 
	- Load pages via Ajax, use Templates (swap out sections of HTML using Template7), inline or dynamic pages
	- Use with other frameworks and template engines
- Performant 
	- Hardware accelerated css animations and transitions 
	
    		.page-on-left {
      			  opacity: 0.9;
    			  -webkit-transform: translate3d(-20%, 0, 0);
    			  transform: translate3d(-20%, 0, 0);
    		}
	- Lazy loading of images support
	- Virtual list support
	- Native scrolling only
	- HTML configurable caching to load pages faster 
	
- Icons - includes very basic ones (menu, search) - use any icon font or library
- Good [docs](http://www.idangero.us/framework7/docs), visual examples, starter apps and forum support
- [Plugins API] (http://www.idangero.us/framework7/docs/plugins-api.html#.Vi-LSRCrSu4) to extend and share

##Syntax
#### jQuery-*like*
`$$('.preview').on('click', function (e) {...}`

#### Templates
`$('.list ul').html(template(params.model));`

    {{#each this}}
                    <li class="swipeout">
                        <div class="swipeout-content">
                            <a href='item.html?itemNum={{@index}}' class="item-content item-link">
        
                                <div class="item-media">
                                    <img src="{{artworkUrl60}}" class="lazy">
                                </div>
    {{/each}}

### Tooling 
- None
- Use PhoneGap/Cordova tooling to build/run on mobile

### Install
- Use bower to install 
	- `$ bower install framework7`
- Or clone/download and use `dist/` folder as a base starter

###[F7 Community Plugins](http://www.idangero.us/framework7/plugins/#.Vi-1uBCrT_Q) 
  - Tap button to immediately go to top when scrolling
  - Welcome screen
  - Apple Watch UI (including optional Home Screen)
  - Keypad for custom keyboards - passcode, calculator
  - Indexed scroll list
  - feeds
  - 3D panels


