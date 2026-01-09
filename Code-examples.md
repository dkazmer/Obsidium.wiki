### Obsidium

Don't feel overwhelmed. Once you see the pattern, implementation couldn't be simpler.

```ts
import { Mutation, Obsidium } from './obsidium';

// for best tree shaking
new Mutation(element)
	.on('add', nodes => console.log('>> added!', nodes))
	.on('remove', nodes => console.log('>> removed!', nodes))
	.on('attr', ({ attribute, target }) => console.log('>> attr!', attribute, target));

// standard use, with destructuring
const { resize, intersection } = Obsidium;

const ro = resize(element).on('resize', ([ent]) => ent.contentBoxSize);

const io = intersection(element).on('intersect', function ([ent]) {
	ent.isIntersecting && this.dump();
});

// subscribe method
const mo = Obsidium.mutation(element).subscribe(([rec], obs) => {
	obs.dump();
	rec.target; 
});
```

### Obsidia

```ts
// element watched for both resize & intersection occurrences
const multiObs = Obsidia<IntersectionObserver | ResizeObserver>(element)
	.on('intersect', ([ent]) => {
		ent.boundingClientRect;
	})
	.on('resize', ([ent]) => {
		ent.contentBoxSize;
		// caution: dumping here will destroy ALL attached observers
	});
```

---
<!-- ![Coded by human ><](https://webshifted.com/tribute/imgs/blog.gif) -->
<img src="https://webshifted.com/tribute/imgs/blog.gif" align="right" />

{ Coded by [human](https://github.com/dkazmer) }
