# PostgreSQL Development Introduction

For absolute beginners.

<details>
  <summary>Warning!</summary>
  I am not a PostgreSQL wizard, and this is not the best guide in the world. If
  you think this article is garbage, then you are right. If you can suggest
  improvements, do it.
</details>

<details>
  <summary>Prerequisites</summary>
  Basic <a href="https://learnxinyminutes.com/docs/c/">C</a>, <a
  href="https://learnxinyminutes.com/docs/git/">Git</a>, <a
  href="https://makefiletutorial.com/">GNU Make</a> and <a
  href="https://learnxinyminutes.com/docs/sql/">SQL</a> knowledge, feeling
  comfortable working within the <a href="https://linuxjourney.com/">Linux
  terminal</a>.
</details>

## Introduction

This article is a proper aggregation of the information already available at
the time of writing. My goal is not to duplicate information, but to lead you
through it step by step.

Your objective is not to learn how to do things, but to learn to figure it our
yourself. It is important to do it as you read it.

## Compile and Install PostgreSQL

First, learn to compile and install PostgreSQL.

Go to [git.postgresql.org][1], find `postgresql.git` and `git clone` that
repository. A build system is used to compile PostgreSQL, the build system is
responsible for finding the dependencies/libraries on disk and
enabling/disabling features. PostgreSQL versions `16` and newer use [Meson][2]
build system, `15` and older rely on [GNU Autoconf][3].

Different build systems require different commands to compile the source code.
A simple online search would give [this][4] page with showing you how to
compile PostgreSQL. [Here][5] is a quick Meson and Autoconf command reference.

To be able to work with multiple major versions simultaneously, create a [git
worktree][6] per each major version. This allows one to work with multiple
branches at the same time. With worktrees there is no need to commit/stash
changes, resolve conflicts, or lose build artifacts to switch branches.

Visit all the URLs, make sure you understand the commands you have to enter.
Compile and install all the currently supported major PostgreSQL versions,
satisfy the dependencies if needed. Install under `$HOME`, not `/usr`, to avoid
`sudo`. Have a quick walk throughout the source tree, `cd` to the root folder
of the repository and observe `tree -d -L 5 | less` output. Have a look at `git
tag` and `git branch --remote`. Use online search to figure out how to run unit
tests, and where to find the entire compilation output.

Read about PostgreSQL [versioning policy][7], notice they support five major
versions at a time.

## Run PostgreSQL

This is what the folder structure looks like when you install multiple
PostgreSQL major versions:

```
├── 13
│   ├── bin
│   ├── include
│   ├── lib
│   └── share
├── 15
│   ├── bin
│   ├── include
│   ├── lib
│   └── share
└── 16
    ├── bin
    ├── include
    ├── lib64
    └── share
```

To be able to execute PostgreSQL binaries by name, you have to add the
appropriate `bin` folder to your `$PATH`. For the development purposes it is
also necessary to switch `bin` directories quickly, without doing `export
PATH="$PATH:/whatever/path`. Here is a shell function to serve that particular
purpose:

```bash
# Choose PostgreSQL bin directory and append it to your $PATH.
pgenv() {
	# Major version
	_pg_ver="$1"
	# Full PostgreSQL `bin` directory path.
	_pg_path="$HOME/.local/usr/psql/$_pg_ver/bin"

	# Freak out if such a directory does not exist.
	if [ ! -d "$_pg_path" ]; then
		echo "$_pg_path does not exist"
		return 1
	fi

	# Remove all paths from $PATH that have `psql` directory in them.
	_clean_path="$(echo "$PATH" | tr ':' '\n' | grep -v psql | tr '\n' ':')"
	# Export new `bin` directory.
	export PATH="${_pg_path}:${_clean_path}"
}
```

Append the above function your `~/.bashrc` or `~/.zshrc`, and reload your shell
config. If you want to work with PostgreSQL 16, run `pgenv 16` in your terminal
window. To change the version, just call it again with a different number. To
verify it works, invoke `which pg_config` to see which one it is going to
execute.

`pg_ctl -D /path/to/cluster/dir start` is usually used to start PostgreSQL. To
run the server in the foreground and see the logs, start the server binary
directly `postgres -D /path/to/cluster/dir`.

[1]: https://git.postgresql.org/gitweb/
[2]: https://mesonbuild.com/
[3]: https://www.gnu.org/software/autoconf/
[4]: https://www.postgresql.org/docs/current/installation.html
[5]: https://wiki.postgresql.org/wiki/Meson
[6]: https://git-scm.com/docs/git-worktree/en
[7]: https://www.postgresql.org/support/versioning/
