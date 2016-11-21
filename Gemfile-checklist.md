[[Checklist|Pull Request Checklists]] for any time you edit a Gemfile:

---
## [Gemfile checklist](https://github.com/everypolitician/everypolitician/wiki/Gemfile-checklist/)
* [ ] 1. all links are secure
* [ ] 2. links to Github use `github:` protocol, not simply `git:`
* [ ] 3. formatting is consistent with our normal Rubocop setup


---

Notes

1 + 2: these two don't necessarily play well together at the minute, so if we do have any sources using the `github` protocol, we need to add a line near the top to force them to https:

```ruby
git_source(:github) { |repo_name| "https://github.com/#{repo_name}.git" }
```

3: This doesn't mean that you need to actually *add* Rubocop to the project if it doesn't already have it for other reasons, or to run it against other files if they're not being covered already for other reasons. Mostly this is just to ensure that we're consistent within the Gemfile around things like single quotes vs double quotes — things that simply running `rubocop -a Gemfile` will clean up. It's OK to ignore "line too long" complaints here. 