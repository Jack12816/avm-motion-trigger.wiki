MAKEFLAGS += --warn-undefined-variables -j1
SHELL := bash
.SHELLFLAGS := -eu -o pipefail -c
.DEFAULT_GOAL := all
.DELETE_ON_ERROR:
.SUFFIXES:

TEST := test
CAT := cat
TAC := tac
SED := sed
GROFF := groff

PAGE_FILES = $(wildcard *.[0-9])
BUILD_PAGES = $(PAGE_FILES:%=build-%.html)
CLEAN_PAGES = $(PAGE_FILES:%=clean-%)

$(BUILD_PAGES): IN_FILE = $(@:build-%.html=%)
$(BUILD_PAGES): OUT_FILE = $(@:build-%=%)
$(BUILD_PAGES):
	-$(TEST) -f $(IN_FILE) && \
		($(CAT) $(IN_FILE) | $(GROFF) -mwww -mandoc -Thtml \
			| $(SED) '/<style type="text\/css">/,+5d;' \
			| $(SED) '/<\/head>/i <link rel="stylesheet" type="text/css" href="../assets/man.css" title="style" />' \
			| $(SED) '/<body>/a <a name="top_of_page">' \
			| $(SED) 's/<\/h2>/ \&nbsp; \&nbsp; \&nbsp; \&nbsp; <a href="#top_of_page"><span class="top-link">top<\/span><\/a><\/h2>/g' \
			| $(SED) 's/<\/a><br>/<\/a> | /g' \
			| $(SED) '/<h1 align="center">/a<div class="toc">' \
			| $(TAC) | $(SED) '/<\/a> | / {s/<\/a> | /<\/a><\/div>/; :loop; n; b loop}' | $(TAC) \
			| $(SED) '/<hr>/d' \
			| $(SED) 's/style="margin-left:11%; margin-top: 1em"/class="p1"/g' \
			| $(SED) 's/style="margin-left:11%;"/class="p1"/g' \
			| $(SED) 's/style="margin-left:22%; margin-top: 1em"/class="p2"/g' \
			| $(SED) 's/style="margin-left:22%;"/class="p2"/g' \
			| $(SED) 's/style="margin-left:33%; margin-top: 1em"/class="p3"/g' \
			| $(SED) 's/style="margin-left:33%;"/class="p3"/g' \
			| $(SED) 's/td width=".*%"/td/g' \
				> $(OUT_FILE))

$(CLEAN_PAGES): FILE = $(@:clean-%=%)
$(CLEAN_PAGES):
	-$(TEST) -f $(FILE) && \
		rm $(FILE)

clean: $(CLEAN_PAGES)
build: $(BUILD_PAGES)
all: build clean
