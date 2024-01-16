If you have a considerable number of personal media files, it is best to organize them
as Plex Personal TV Shows. You will be able to group media files into Shows, which in turn,
will support multiple seasons. Examples are provided below.

### Personal TV Shows

Though Plex local media default support for Shows will recognize multiple episodes placed
in the same directory, this agent requires all single episode media assets to be nested
in its own single directory. More about Plex naming conventions could be found here -
[Naming and Organizing Your TV Show Files](https://support.plex.tv/articles/naming-and-organizing-your-tv-show-files/).

In the example below, `My Home Shows` is the root of our Plex TV Shows library, where
`Family Legacy` videos will appear as a single Show, and its videos are grouped into,
years which will appear as seasons. Note, that Plex will render a proper year number as
the season number (`2001` in our case). Most importantly, all files that correspond to
a single video (episode) are nested in a dedicated folder, named the same way as the
episode video file without the extension.

```
  /My Home Shows
    /Family Legacy
      background.jpg
      background-1.jpg
      poster.jpg
      show.info
      theme.mp3
      /Family-2001
        season-2001-background.jpg
        season-2001-poster.jpg
        /Family-2001 - s2001e01 - Easter Egg Hunt
          episode.info
          Family-2001 - s2001e01 - Easter Egg Hunt.jpg
          Family-2001 - s2001e01 - Easter Egg Hunt.mov
```

Note, that it's possible to use multiple episode images by appending thumb, e.g.
`Family-2001 - s2001e01 - Easter Egg Hunt-thumb1.jpg`.  In Plex, they are sorted
alphabetically, so `-thumb1.jpg` will take precedence over the default one in our
example.

Support for parsing the video, image, and audio (theme) content comes from the
default Local Media Assets agent; whereas our agent is responsible for parsing the
`.info` files, which are assumed to be named and located as in the example above.

To learn more about the format of the `.info` files, read the
[Info Files](https://github.com/mrzhenya/plex-plugins/wiki/Info-Files) page.

### Personal Movies

Movie files can be placed in their own directories or all reside in a single folder.
More about Plex naming conventions could be found here -
[Naming and organizing your Movie files](https://support.plex.tv/articles/naming-and-organizing-your-movie-media-files/).

Here is an example:

```
  /My Home Movies
    Home Movie (1999).info
    Home Movie (1999).jpg
    Home Movie (1999).mp4
    Home Movie (2021).info
    Home Movie (2021).jpg
    Home Movie (2021).mov
```
