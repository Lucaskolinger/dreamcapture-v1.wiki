The detail-page for each project can be composed of the following components. Please open an issue once different component configurations are needed.

- [[VideoHeader]] ```<video-header></video-header>``` 
- [[VideoHeaderYt]] ```<video-header-yt></video-header-yt>``` 
---
- [[TextPosterSection]] ```<text-poster-section></text-poster-section>```
---
- [[TeamSection]] ```<team-section></team-section>``` 
- [[TeamCard]] ```<team-card></team-card>```
---
- [[CastSection]] ```<cast-section></cast-section>```
- [[CastCard]] ```<cast-section></cast-section>```

### Adding new projects
- To create a new page, just add a new ```.md``` file inside ```/content/projects```. Add the project data as yaml-frontmatter.
- The filename will then be used as the url slug: ```www.dreamcapture.de/projects/filename```.
- To compose a page, the components need to be pasted after the yaml-frontmatter inside of each project's markdown-page.
- To provide the required attributes, just use ```attr="value"```. If you want to use values stored inside the yaml-frontmatter, just prefix with ```:``` like so: ```:attr="value"```.




