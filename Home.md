# Welcome to the Essential Establishment Generator wiki!

This is still a work in progress.

# Compiling the Generator
You will need the latest version of [Tweego](https://www.motoslave.net/tweego/docs/) and [SugarCube](http://www.motoslave.net/sugarcube/2/). CD to the Eigengrau directory, and use `tweego -f sugarcube-2 -o EEEG.html Essential\ Establishment\ Generator/ --head=HeadContent/main.txt` to compile things all nicely.

## JavaScript Style Guide
So, most of the stuff doesn't follow the style guide, but I'm gradually changing it all over (an automatic formatter & linter is a magical thing!). For all *future* content, please follow [the Standard style guide](https://github.com/standard/standard) on how to notate JavaScript. Single quotes please.

### Updating non-compliant style stuff
Please do! But, make sure that you've caught everything- some of the earlier variables don't follow $fooBarBah style capitalising of new words, and all sorts of variables are littered throughout the whole thing, so please make sure that you're not "fixing" one bit, and then breaking it in four other places.

## Submitting direct content additions (i.e. just simply adding stuff to an array)
This is really easy, and a great way to get started contributing! Please ensure that you have included the appropriate double quote marks and commas. The last string in array should have a comma after it like so: `<<set $bim to ["foo", "bar", "bah",]>>`. This is in case the next person to add to that array forgets to include a comma the first time around.

## Adding new functions and content
Please do! 