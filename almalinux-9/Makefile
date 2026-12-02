.PHONY: all
all: Containerfile-9.8
all: Containerfile-9.9

.PHONY: clean
clean:
	rm -f Containerfile-9.*

Containerfile-9.%: Containerfile-vault
	env release=9.$* envsubst '$$release' <Containerfile-vault >$@

Containerfile-9.9: Containerfile-fixed
	env release=9.9 envsubst '$$release' <Containerfile-fixed >$@
