## During release

### Testing

- [ ] Functional test, especially the consensus stage

### Modify files

- [ ] Update `README.md`
- [ ] Update version in `package.json`
- [ ] Check if MongoDB version in `docker-compose.yml` is still up to date
- [ ] Possibly update version of openevocracy docker container in `docker-compose.yml`

### Git handle branches/tags

- [ ] If full version: Create new Github branch for version

...

- [ ] If sub-version: Update version branch to latest commit (via pull request)

```
git checkout v0.3
git merge dev
git push
git checkout dev
```

- [ ] Update version branch on Github to `latest` commit (via pull request)

```
git checkout latest
git merge dev
git push
git checkout dev
```
- [ ] Create tag and release on Github

## After release

- [ ] Increase version in `package.json`
