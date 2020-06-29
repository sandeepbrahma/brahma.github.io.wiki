

Promises >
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