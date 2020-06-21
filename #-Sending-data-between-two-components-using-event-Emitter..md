# Sending data between two components using event Emitter.

post.model.ts:

`export interface Post {`
    `title: string;`
    `content: string;`
`}`

/**
*using Event Emitter. It can only be caught in the root html, as shown in the next section
*/

`import { Component, EventEmitter, Output } from '@angular/core';`
`Using Event Emitter:`
`@Output() postCreated = new EventEmitter<Post>();`

`onAddPost(form: NgForm) {`
    `if (form.invalid) {`
      `return;`
    `}`
    `this.postService.addPosts(form.value.title, form.value.content)`
    `const newPost: Post = { title: form.value.title, content: form.value.content };`
    `this.postCreated.emit(newPost);`
  `}`


/**
*In app.component.html . Whenever postCreated emits an event it is sent in the root html, which can be
*captured in the selector of that component.
*Now, after getting the newPost in $event , we call an method called onPostAdded() , you can name it anything, *to get the data . This is captured in special variable $event.
*/

<app-header></app-header>
<main>
    <app-post-create (postCreated)="onPostAdded($event)"></app-post-create>
    <app-post-list [posts]="storedPosts"></app-post-list>
</main>


/**
*app.component.ts
*/
export class AppComponent {

  storedPosts: Post[] = [];
  onPostAdded(post) {
    this.storedPosts.push(post);
  }

}

/**
*post-list.component.ts
*/

import { Component, OnInit, Input } from '@angular/core';
import { Post } from '../post.model';

@Component({
  selector: 'app-post-list',
  templateUrl: './post-list.component.html',
  styleUrls: ['./post-list.component.scss']
})
export class PostListComponent implements OnInit {

  @Input() posts: Post[] = [];
  constructor() { }

  ngOnInit(): void {
  }

}
