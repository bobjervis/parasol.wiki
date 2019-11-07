You may generate a set of API documentation web pages by running the following command:

`paradoc -X . <output-directory> /usr/parasol/latest/src/lib`

The output directory will be created if it doesn't exist.
If it does exist it must be writeable.

The command should produce output like:

`Writing to <output-directory>
[0] Library /usr/parasol/latest/src/lib
Could not read template2.html file from /usr/parasol/v0.1.0/bin/../template/template2.html
`
When done, there should be a file named index.html in the output directory (along with a lot of other stuff).
Load that page into your browser and you will see a page of namespaces and links to further documentation.

The API documentation is incomplete. In particular, if a namespace has no comments next to it in the index.html page, that namespace is very incomplete. Namespaces from 'parasol:stream' to the end of the list are still being reviewed and completed.