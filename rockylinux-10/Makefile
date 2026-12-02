.PHONY: all
all: Containerfile-10.2
all: Containerfile-10.3

.PHONY: clean
clean:
	rm -f Containerfile-10.*

Containerfile-10.%: Containerfile-vault
	env release=10.$* envsubst '$$release' <Containerfile-vault >$@

Containerfile-10.3: Containerfile-fixed
	env release=10.3 envsubst '$$release' <Containerfile-fixed >$@
