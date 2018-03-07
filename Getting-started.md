## First of all you have to install the package
### Installation with yarn
```sh
$ yarn add carnotite
```

### Installation with npm (not recommended)
```sh
$ npm install carnotite --save-prod
```

## Next step if you want to emit from your class.
[Event emitter](https://github.com/azuwey/carnotite/wiki/Event-emitter)
```typescript
import { EventDispatcher, IEventDispatcher } from 'carnotite';

export default class Button {
	@EventDispatcher
	private _eventDispatcher!: IEventDispatcher;

	public addToCar(item: {
		id: number,
		count: number
	}) {
		this._eventDispatcher.emit('addToCar', item);
	}
}
```

## Next step if you want to listen from your class.
[Event listener](https://github.com/azuwey/carnotite/wiki/Event-Listener)
```typescript
import { EventDispatcher, EventListener, IEventDispatcher } from 'carnotite';

export default class Car {
	@EventDispatcher
	private _eventDispatcher!: IEventDispatcher;

	@EventListener('addToCar')
	private listen(item: {
		id: number,
		count: number
	}) {
		console.log(item);
	}
}
```