## Dev Environment
URL: `https://dev.api.pharma-connect.in/`

PORT: **3000**

Governed by user: `sameena_dev`

### Run In background using pm2 (this can only be run by the user: `github-act-cicd`)
```
pm2 start 1
```
### stop background process running using pm2 (this can only be run by the user: `github-act-cicd`)
```
pm2 stop 1
```
### restart background process running using pm2 (this can only be run by the user: `github-act-cicd`)
```
pm2 restart 1
```

## Prod Environment

URL: `https://api.pharma-connect.in/`

PORT: **8080**

Governed by user: `github-act-cicd`

### Run In background using pm2
```
pm2 start 0
```
this can only be run by the user: `github-act-cicd`

### stop background process running using pm2
```
pm2 stop 0
```
### restart background process running using pm2
```
pm2 restart 0
```
