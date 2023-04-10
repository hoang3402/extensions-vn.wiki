In each of the source methods, I am returning a MangaID, and sometimes a ChapterID? What if I need two different MangaIDs for two different functions?

Below is a flowchart on how data flows between methods within Paperback. It is possible to return different IDs as need be, as long as it's consistent.

Case 1: The Manga is being selected from the 'Search' view Case 1
![image](https://user-images.githubusercontent.com/54090585/230929115-165d8cf9-cf7e-4f29-b38c-f4ade3ba89f7.png)

Case 2: The manga is being loaded from the library Case 2
![image](https://user-images.githubusercontent.com/54090585/230929149-32109d78-5c3b-4b95-9718-9249abb918a0.png)
