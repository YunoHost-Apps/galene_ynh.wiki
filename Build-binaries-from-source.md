## Get the source code 
```
git clone https://github.com/jech/galene
```

## Buils GO binatires 

- `cd` into the package
- Build the GO binary for each platform: amd64, arm64, arm

```
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -ldflags='-s -w'

CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -ldflags='-s -w'

CGO_ENABLED=0 GOOS=linux GOARCH=arm go build -ldflags='-s -w'
````

## Creat `tar.gz` files

```
tar -czf galene_VERSION_Linux_ARCH.tar.gz galene_VERSION_Linux_ARCH
```

## Edit shasum file
```
shasum -a 256 galene_VERSION_Linux_ARCH.tar.gz
