# CallBacks


`console.log('start');`

`function loginuser(email, password, callback) {`

    setTimeout(() => {

        callback({ email: email });

    }, 1500);

}

`function getVideos(email, callback) {`

    setTimeout(() => {

        callback(["video1", "video2", "video3",]);

    }, 1500);

}


`function getVideoTitle(videos, callback) {`

    setTimeout(() => {

        callback('title of the video');

    }, 1000);

}

`const userMail = loginuser("messi.brahma@gmail.com", "234452232", (user) => {`

    console.log(user);

    getVideos(user.email, (videos) => {

        console.log(videos);

        getVideoTitle(videos[0], (title) => {

            console.log(title);

        });

    });

`});`

`console.log(userMail);`

`console.log('finisher');`



# Promises >
Promises is an object that basically gives us a 'resolve' or 'reject' of asynchronous operations.

`const promise = new Promise((resolve, reject) => {`

    setTimeout(() => {`

        resolve({ user: "edd" });

        reject(new Error("error : user not logged in "));

        // reject("error");


    }, 1500);

});

promise.then((user) => {

    console.log("--@ User is @--  " + user.user);

})

    .catch((err) => {

        console.log(err);

    })

# Rewritting the first callback using promises

function loginuser(email, password) {

    return new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve({ email: email });
        }, 1500);

    })

}
function getVideos(email) {

    return new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve(["video1", "video2", "video3",]);
        }, 1500);
    })

}


function getVideoTitle(videos) {

    return new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve('title of the video');
        }, 1000);
    })

}


loginuser('ed', 'bulb')
    .then((user) => getVideos(user.email))
    .then(videos => getVideoTitle(videos[0]))
    .then(details => console.log(details))

# Async/Awate > 
Syntactical suger for Above

loginuser('ed', 'bulb')
    .then((user) => getVideos(user.email))
    .then(videos => getVideoTitle(videos[0]))
    .then(details => console.log(details))

can be written with Async / Await as below.

`async function display() {`

    const user = await loginuser('ed', '21345');

    const videos = await getVideos(user.email);

    const details = await getVideoTitle(videos[0]);

    console.log(details);

}

`display();`