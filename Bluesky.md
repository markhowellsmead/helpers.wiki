## Create post

```javascript
import { BskyAgent } from '@atproto/api';

const agent = new BskyAgent({
	service: 'https://bsky.social',
});
await agent.login({
	identifier: 'handle.example.com',
	password: 'my-app-password',
});

await agent.post({
	text: 'Hello world! I posted this via the API.',
	createdAt: new Date().toISOString(),
});

```