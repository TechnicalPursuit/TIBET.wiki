The [TIBET Shell](The-TIBET-Shell) and [Tag Library](The-TIBET-Tag-Library)
give you a lot of raw material for scripting your applications via markup. In
this document we'll explore some common scenarios which should help you get
more out of the shell and tag library.

To get the most out of this document you should be familiar with the
[Shell](The-TIBET-Shell), [Tag Library](The-TIBET-Tag-Library), and
[Console](The-TIBET-Console). If you haven't reviewed those documents
we'd recommend you do that before working through the examples presented
here.

This document is presented in an expanded cookbook format and focuses on
TSH. If you'd like help with general TIBET recipes see the [TIBET
Cookbook](The-TIBET-Cookbook).

# Data Access

### Access a URL:

    http://www.google.com
    http://localhost:8080/TIBET-INF/bin/test/zips.txt

### Access a URL - redirect output to a variable:

    http://www.google.com .> goodata

### Access a URL - pipe to Regex to filter:

    http://localhost:8080/TIBET-INF/bin/test/zips.txt .| /WASHINGTON/g
    http://www.google.com .| /<a (.*?)>(.*?)<\/a>/g

### Access a URL - pipe to Regex to filter - redirect output to a variable:

    http://localhost:8080/TIBET-INF/bin/test/zips.txt .| /WASHINGTON/g .> washcodes
    http://localhost:8080/TIBET-INF/bin/test/zips.txt .| /"(\d+)","DC","WASHINGTON",([^,]+),([^,]+)/g .> washlatlon

### Access a URL - pipe to Regex to filter - splat pipe (auto-iterate over Array) to format string for output

    http://www.google.com .| /<a (.*?)>(.*?)<\/a>/g .|* 'link text ${2}'
    http://localhost:8080/TIBET-INF/bin/test/zips.txt .| /"(\d+)","(\d+)","DC","WASHINGTON",([^,]+),([^,]+)/g .|* 'Zip: ${2} Lat: ${3}, Long: ${4}'

### Access a URL - pipe to Regex to filter - splat pipe (auto-iterate over Array) to format string for output - write to a file in the 'TIBET-INF/tmp' directory (in the TAP):

    http://www.google.com .| /<a (.*?)>(.*?)<\/a>/g .|* 'link text ${2}' .>! http://localhost:8080/TIBET-INF/tmp/goolinks.txt
    http://localhost:8080/TIBET-INF/bin/test/zips.txt .| /"(\d+)","(\d+)","DC","WASHINGTON",([^,]+),([^,]+)/g .|* 'Zip: ${2} Lat: ${3}, Long: ${4}' .>! http://localhost:8080/TIBET-INF/tmp/washziplatlon.txt

    myzips .| /"(\d+)","(\d+)","DC","WASHINGTON",([^,]+),([^,]+)/g .|* 'Zip: ${2} Lat: ${3}, Long: ${4}' .>! file:///Users/bedney/dev/tibet/trunk/app/tap/demo/demozips.txt


### Retrieve data from Google via JSON and put it into a variable

    jsonp://ajax.googleapis.com/ajax/services/search/web q=football v=1.0 .> gooData


### Store the data variable value to a text file:

    gooData .>! ~/demo/testdata.txt


# Reflection

### Get the names of all methods on the Array 'instance prototype' (i.e. all Array instance methods)

    Array.getInstPrototype().getMethods() .|* 'name'

### Get the names of all methods on 'TP', splat pipe (auto-iterate over Array) to ask each for their method 'name' and then splat-query-pipe that to filter for names that contain 'Content'

    TP.getMethods() .|* 'name' .|?* 'Content'


# Custom Tags

### Invoke a custom tag:

    'Hi there' .| <demo:sayhello/>

### Invoke a rich text editor:

    <xctrls:richtext/>

### Invoke a Google Map:

    <xctrls:map type="google"/>


# Graphics

### Draw a red circle:

    <svglite:svg width="100" height="100"><svglite:circle cx="50" cy="50" r="25" fill="red"/></svglite:svg>

### Draw a blue rect:

    <svglite:svg width="100" height="100"><svglite:rect x="25" y="25" width="50" height="50" fill="blue"/></svglite:svg>

