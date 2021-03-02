# Create your own template

If you want create a new LaTeX template, follow this simple steps:
1. Create template name folder in the `templates` directory.
2. Insert all LaTeX files in this folder. Usually i put `main.tex` with preamble and some contents files.
3. Use this command to regenerate `internal/templates/main.go` file. The code bellow provide to include all your folder content to binary file main.go bin-data file. Certanly, you need install go-bindata first.
```bash
go-bindata -o internal/templates/main.go templates//...
```
4. Final step. Change `package main` line to `package templates` in `internal/templates/main.go` file.

# Templates description