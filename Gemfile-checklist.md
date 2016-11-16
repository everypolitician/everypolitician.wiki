[[Checklist|Pull Request Checklists]] for any time you edit a Gemfile:

* [ ] all links are secure
* [ ] links to Github use `github:` protocol, not simply `git:`
* [ ] file passes Rubocop with our normal setup (in particular, single quotes rather than double)


---

NB: the first two of these don't necessarily play well together at the minute, so we need to add a line near the top to change the `github:` links to use https:

```ruby
git_source(:github) { |repo_name| "https://github.com/#{repo_name}.git" }
```