HUGO ?= $(shell command -v hugo 2>/dev/null || echo "docker run --rm -it -v $$(cd .. && pwd):/repo --workdir /repo/_source -p 1313:1313 hugomods/hugo:std-exts hugo")

all: build save

clean:
	rm -rf docs

build: clean
	$(HUGO) --minify

save:
	git pull	
	git add ..
	git commit -m 'site update'
	git push

dev: clean
	$(HUGO) server -D --renderToMemory

serve: clean
	$(HUGO) server -D --renderToMemory

post:
	$(HUGO) new posts/$(shell date +'%Y_%m_%d_.md')