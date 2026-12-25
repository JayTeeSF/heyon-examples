# Build the Heyon blog with Waypost

[Watch the film and jump to any chapter](https://www.heyon.dev/examples/) · [Open the draft](announcement.md) · [Inspect the dashboard](app/views/editor/new.html.ehey) · [Check the benchmark data](https://www.heyon.dev/benchmarks/)

Start with an empty News page. Write the announcement, attach the Heyon wordmark and the recording, then save a draft. Open the public page before publishing. Return to the editor and publish the post.

Eliam narrates the 12 minute, 16 second walkthrough. The commands and edits replay the build with shorter waits. Browser views come from the compiled local app. The closing comparison covers five routes in a separate bookstore application. The blog uses its own database and routes.

## Set up this Mac

The demonstration requires the Heyon SDK, the local Waypost (`hey_waypost`) 0.1.14 checkout, Bash, Apple command line tools and a browser. Waypost has its own version number. Its publishing dashboard currently requires a SQLite HTML project. Run one of the two paths below, then continue with **Test and build**. Use Bash for the key prompts.

~~~bash
bash
export WAYPOST_ROOT="$HOME/dev/hey_waypost"
export PATH="$HOME/.heyon/bin:$WAYPOST_ROOT/bin:$PATH"
heyon --version
hey-waypost version
~~~

### Run the included project

Change into the folder containing this README. The separate database and media paths below keep an existing journal intact. Pick fresh paths for an empty run.

~~~bash
export DATABASE_PATH=tmp/review.sqlite3 MEDIA_DIR=tmp/review-media
"$WAYPOST_ROOT/bin/link-local" .
./bin/setup
hey-waypost db:migrate
~~~

### Recreate the site from an empty directory

~~~bash
mkdir blog-demo && cd blog-demo
hey-waypost new --help
hey-waypost new journal --db=sqlite
cd journal
ls
find app -type f | sort
"$WAYPOST_ROOT/bin/link-local" .
./bin/setup
hey-waypost generate model Post title:string body:text
hey-waypost generate dashboard Post --at=editor
hey-waypost db:migrate
~~~

For an interactive setup, use `hey-waypost new journal --wizard` in place of the new-project command. The site generator also offers `--db=mysql` and `--db=postgres` with their corresponding drivers and database servers. Use SQLite for this dashboard.

### Follow the dashboard address

`--at=editor` spells out the default. Open [config/routes.hey](config/routes.hey) and find the line the generator added.

~~~hey
WaypostRouter.get('/editor', EditorController.form)
~~~

A browser asks for `/editor`. The [form function](app/controllers/editor_controller.hey) checks that a key is configured and renders [the dashboard](app/views/editor/new.html.ehey). Waypost checks the submitted key before it returns a draft or allows an action.

Prefer `/admin`? Run `hey-waypost generate dashboard Post --at=admin` **in place of** the dashboard command above. The generated route calls the same function. Keep the generated paths when editing your routes. Replace `/editor` with `/admin` in the test URLs and browser addresses. The controller and view filenames stay the same. Each site gets one address. The editor, publisher and admin all visit it. There is no `/publisher` page.

Open [the post policy](app/policies/post_policy.hey) to see who can save, submit, publish or return an article. The server checks each action. The dashboard uses the returned permissions to choose which buttons to show. The generated dashboard reads the permissions from the server.

The generator writes [the editor controller](app/controllers/editor_controller.hey), [the dashboard](app/views/editor/new.html.ehey), [the entry point](main.hey) and the migrations. Leave those files in place. Keep your own timestamps. Replace or create the following files using the linked full text. Start at line one in each file.

| File | What changes |
| --- | --- |
| [Post model](app/models/post.hey) | Read the newest public rows first. |
| [Routes](config/routes.hey) | Connect News, Principles, dashboard requests and media. |
| [Home controller](app/controllers/home_controller.hey) | Choose each page and present the stored body as `html`. |
| [Layout](app/views/layouts/application.html.ehey) | Share navigation and styles. |
| [News](app/views/home/index.html.ehey) | Check `len(posts)`, render each article and turn local audio links into players. |
| [Principles](app/views/home/about.html.ehey) | Add the second public page. |
| [Application tests](specs/app_spec.hey) | Run all eleven assertions in a separate database. |

## Test and build

~~~bash
unset NEWS_TOKEN NEWS_EDITOR_TOKEN NEWS_PUBLISHER_TOKEN
hey-waypost routes
hey-waypost test
mkdir -p build
heyon build --release main.hey -o build/journal
file build/journal
~~~

## Publish one post

Save [announcement.md](announcement.md), [logo.png](logo.png) and [opening.wav](opening.wav) together. Choose a fresh random secret of at least 32 characters. Paste the secret at the `read` prompt and press Return. Bash hides what you paste. Enter each command separately.

~~~bash
read -rs NEWS_TOKEN
export NEWS_TOKEN
export HEY_HOST=127.0.0.1 HEY_PORT=47832
./build/journal
~~~

1. Visit [News](http://127.0.0.1:47832/) and [Principles](http://127.0.0.1:47832/about).
2. Open [the dashboard](http://127.0.0.1:47832/editor) and enter the same key. Choose **New post**.
3. Use **Choose Files** to select the Markdown, PNG and WAV together. The browser loads the text and checks the file references.
4. Choose **Save draft**. The public page stays empty. **Preview** saves outstanding edits and renders the draft. **Publish** makes the saved version public. **View site** opens News.

The dashboard uses JavaScript. Each attachment can be up to 1 MiB. The Markdown limit is 64 KiB. Interrupted uploads can leave unreferenced files. The comparison harness has a separate automated client. You can complete every browser step without it.

## Hand a correction to a publisher

Press Control-C in the server terminal. Set two distinct random secrets. Enter each separately.

~~~bash
unset NEWS_TOKEN
read -rs NEWS_EDITOR_TOKEN
read -rs NEWS_PUBLISHER_TOKEN
export NEWS_EDITOR_TOKEN NEWS_PUBLISHER_TOKEN
./build/journal
~~~

| Session | Action | Public result |
| --- | --- | --- |
| Editor | Open the article, add a sentence, save, preview and send for review. | The old article stays live. |
| Publisher | In another browser session use the publisher key, open the title and preview the saved revision. | No change until approval. |
| Publisher | Choose **Publish changes** or **Return to editor**. | Approval replaces the public copy. A returned draft stays private. |
| Publisher or admin | Open a live post and choose **Unpublish**. | News loses the article. The editable draft remains. |

An admin can perform both jobs. A later save invalidates the submission. A stale update returns HTTP 409. Reopen the draft to review the current revision. The dashboard orders working copies by descending draft ID. News orders public copies by descending public ID. Corrections keep their place. Withdrawing and republishing creates a new public row.

## Run read-only

Stop the process with Control-C. In the same terminal run the following commands.

~~~bash
unset NEWS_TOKEN NEWS_EDITOR_TOKEN NEWS_PUBLISHER_TOKEN
./build/journal
~~~

Reload News and press Play. In a second terminal, verify the dashboard returns 404.

~~~bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:47832/editor
~~~

Control-C stops the local server. Role keys let you demonstrate permissions on loopback. They do not identify individual people. A public deployment needs real identity, authorization, secret handling, persistent database and media storage, and a separate deployment test. [Kamal 2 walkthrough from 37signals](https://www.youtube.com/watch?v=QC4b2teG_hc).
