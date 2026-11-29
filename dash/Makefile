SHELL := /bin/bash
.DEFAULT_GOAL := build

.PHONY: deps toolchain source patches gen-patches config build boot brutal all clean distclean notes notes-check

deps:
	bash scripts/install-deps.sh

toolchain:
	bash scripts/fetch-toolchain.sh

source:
	bash scripts/sync-aosp.sh

patches: source
	bash scripts/apply-patches.sh

gen-patches:
	bash scripts/gen-patches.sh

config: toolchain patches
	FAST="$(FAST)" DASH_PERF="$(DASH_PERF)" VER_BTF="$(VER_BTF)" bash scripts/configure.sh

build: config
	VER="$(VER)" bash scripts/build.sh

boot: build
	bash scripts/make-boot.sh

brutal:
	bash scripts/build-tcp-brutal.sh

notes:
	python3 scripts/collect-notes.py

notes-check:
	python3 scripts/collect-notes.py --check

all: boot

clean:
	rm -rf out

distclean: clean
	rm -rf src toolchains
