[[Checklist|Pull Request Checklists]] for any time you edit a Gemfile:

* [ ] all links are secure
* [ ] links to Github use `github:` protocol, not simply `git:`
* [ ] formatting is consistent with our normal Rubocop setup (in particular, single quotes rather than double; we can ignore "line too long" warnings)


---

Notes

1) the first two of these don't necessarily play well together at the minute, so if we do have any sources using the `github` protocol, we need to add a line near the top to force them to https:

```ruby
git_source(:github) { |repo_name| "https://github.com/#{repo_name}.git" }
```

2) The third entry doesn't mean that you need to actually *add* Rubocop to the project if it doesn't make sense to have it for other reasons. Mostly this is just to ensure that it's consistent in things like single quotes vs double quotes — things that simply running `rubocop -a Gemfile` will clean up.