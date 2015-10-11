MAKEFLAGS += --warn-undefined-variables -j1
SHELL := bash
.SHELLFLAGS := -eu -o pipefail -c
.DEFAULT_GOAL := all
.DELETE_ON_ERROR:
.SUFFIXES:

TEST := test
CAT := cat
GROFF := groff

PAGE_FILES = $(wildcard *.[0-9])
BUILD_PAGES = $(PAGE_FILES:%=build-%.html)
CLEAN_PAGES = $(PAGE_FILES:%=clean-%)

$(BUILD_PAGES): IN_FILE = $(@:build-%.html=%)
$(BUILD_PAGES): OUT_FILE = $(@:build-%=%)
$(BUILD_PAGES):
	-$(TEST) -f $(IN_FILE) && \
		$(CAT) $(IN_FILE) | $(GROFF) -mandoc -Thtml > $(OUT_FILE)

$(CLEAN_PAGES): FILE = $(@:clean-%=%)
$(CLEAN_PAGES):
	-$(TEST) -f $(FILE) && \
		rm $(FILE)

clean: $(CLEAN_PAGES)
build: $(BUILD_PAGES)
all: build clean
