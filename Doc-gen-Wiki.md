## More about document templates.

> I want to create new template, how to do that?

So, all you need is to create a template name folder in the templates directory and put all .tex files here. Every time if you change files in the template folder, you must regenerate `internal/templates/main.go` file, to include files to the binary file. To do this, use [go-bindata](https://github.com/go-bindata/go-bindata) package.
```bash
go-bindata -o internal/templates/main.go templates//...
```
Then change `package main` to `package templates` in `internal/templates/main.go` file.