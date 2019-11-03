* Edit `VER_*` environment variables in `.travis.yml`

```
git commit -m "bump versions"
git tag v0.1.0
git push
git push --tags
```

* _Travis CI deploys documentation automatically_

* [Draft new release](https://help.github.com/en/github/administering-a-repository/creating-releases) for the newly pushed tag