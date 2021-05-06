## During release

### Testing

- [ ] Functional test, especially the consensus stage

### Modify files

- [ ] Update `README.md`
- [ ] Check version in `package.json`
- [ ] Check if MongoDB version in `docker-compose.yml` is still usable / up-to-date
- [ ] If full version: update version of openevocracy docker container in `docker-compose.yml`

### Git handle branches/tags

- [ ] If full version: create new Github branch for version

...

- [ ] If sub-version: update version branch to latest commit

```
git checkout v0.3
git merge dev
git push
git checkout dev
```

- [ ] Update `stable` branch on Github to latest commit

```
git checkout latest
git merge dev
git push
git checkout dev
```

- [ ] Create tag and release on Github

## After release

- [ ] Increase version in `package.json`
