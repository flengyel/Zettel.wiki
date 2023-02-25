## ID format

My Zettel IDs are alphanumeric and satisfy the following regex:

`((\w{1,4}\.){2,}\d\w{3})`

This says, "at least two dot-delimited nonempty sequences of alphanumeric characters each of length at most four, followed by a sequence of consisting of one digit followed by three alphanumeric characters." This regex was chosen after some experimentation. One consideration was to avoid matching non-ID text in any document.

---

## Alphabetic index

Here is an image in Zettlr

![image](https://user-images.githubusercontent.com/431946/221370292-f133d0a9-003a-4fc0-a637-db6390b2726a.png)

