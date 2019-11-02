# How to build


```
docker run --rm --volume="${PWD}:/srv/jekyll" --volume="${PWD}/vendor/bundle:/usr/local/bundle" -it jekyll/jekyll:3.8.5 jekyll build
```

```
docker run --name intervaldocs --rm -p 51784:4000 --volume="${PWD}:/srv/jekyll" --volume="${PWD}/vendor/bundle:/usr/local/bundle" -it jekyll/jekyll:3.8.5 jekyll serve --drafts --force_polling
```

After that website will be accessible on the address http://localhost:51784