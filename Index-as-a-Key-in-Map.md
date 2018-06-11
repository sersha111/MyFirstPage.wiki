1) the list and items are static–they are not computed and do not change;
2) the items in the list have no ids;
3) the list is never reordered or filtered.
When **all** of them are met, you may s**afely use the index as a key**.

Otherwise, you can use shorid

https://github.com/dylang/shortid
https://www.npmjs.com/package/resume-generator

An example:

var shortId = require('..');

var i = 10;
while (i--) {
    console.log(shortId.generate());
}