`import fetch from 'node-fetch';`
`import FormData from 'form-data';`
`import fs from 'fs';`

`async function uploadJpeg() {`
    `const form = new FormData();`
    `form.append('file', fs.createReadStream('img/welcome.jpeg'));`

    `const response = await fetch('https://api-partners.insideads.net/ads/uploadImage?userId=123&adId=24', {`
        `method: 'POST',`
        `headers: { "authorization": "token 5c3805ffea58b6a1edbd6e23b3c57e1fac4bfaf7ab1de4126026b721e4cb2123" },`
        `body: form`
    `});`

    `const result = await response.text();`
    `console.log(result);`
`}`

`uploadJpeg().catch(console.error);`