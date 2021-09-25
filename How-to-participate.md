So you found a poster location I do not have on the map? Great, the more information the map contains, the better!
Now, I chose to host this map on GitHub so that anyone can contribute. The downside: you need to know your way round GitHub...

## -1.1 Take a screenshot of the poster, with as much surrounding details as possible
Having a screenshot is unfortunately the only way for me to know this location is confirmed, and it is used on the map.

## -1.2 Take a screenshot of your map, zooming as much as you can on your character mark
This will be used to pinpoint the exact location on the map, as such, zooming is optional but makes it easier. We will not keep this screenshot on the repository.

### You haven't taken these screenshots?
These are unfortunately mandatory to keep the map as healthy as possible... Come back with those another time!

## 0. Have a GitHub account
If you do not know GitHub, the [Getting Started page](https://docs.github.com/en/get-started) is your go-to. Once you are accustomed with it, come back here to know how to contribute.

## 1. Fork the repository, then download it on you computer
You can put the directory wherever you like, it doesn't matter.

## 2. Open the `debug` map
1. Go in the `debug` folder in your downloaded repository. 
2. Chose in which map you want to add the location.
3. Open the html file (`*_index_debug.html`) in your browser 

## 3. Open the poster location file
1. Go in the `maps` folder in your downloaded repository. 
2. Chose in which map you want to add the location.
3. Open the poster location file (`*_markers.csv`) in your preferred editor. 

## 4. Find the coordinates
By comparing with the Click on the exact location (the middle blue dot  in your map screenshot. By clicking on the map, the coordinates (in the right format) will be added to your clipboard.

## 5. Add the location in the `marker` file
1. Assign your location to one of the compound, see the screenshot column (I chose to use the first word of each compound, in lowercase). Do not worry, it doesn't really matter at the moment that is in the right boundaries...
2. Go the last added line (bigger number for that compound in the screenshot column), and insert a new line with the following values
   * `poster` in the first column
   * paste the coordinates you just found on step 4. on the second column
   * chose whether the poster is `inside` (you need to use a door to get to it), `outside` (you don't need to use a door to get to it...) or `underground` in the third column. This is entirely subjective, find what suits most...
   * add the name of the screenshot of the poster you took in the fourth column, please follow the syntax (see other names in the same column)

## 6. Put the poster screenshot in the `screenshots` directory of the right map
1. In the same directory you chose on step 3., go in `images`, then `screenshots`
2. Put your poster screenshot here
3. Make sure it has the same name than what you wrote on step 5. (watch out for the extension)!

## 7. Ask for a pull request
I'll review it as soon as possible. 
Of course, if you end up sending me thousands of pull requests with legit locations, I'll grant you access, it'll be easier, uh...

   