## Selecting upstream / head
When a conflict happens where we know our file or the upstream file is the valid one we do not need to manually resolve conflicts by editing the files.
Instead we can use either of these recipes:

1. Upstream file is the 'good' one.

`$ git checkout --theirs <file>`

`$ git add <file>`

2. origin file is the 'good' one.

`$ git checkout --ours <file> (or git checkout --head <file>)`
`$ git add <file>`