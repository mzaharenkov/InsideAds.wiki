<pre>
import fetch from 'node-fetch';

async function setAdPost(userId, adId, body) {
    const response = await fetch(`https://api-partners.insideads.net/ads/setAdPost?userId=${userId}&adId=${adId}`, {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            "authorization": "token 5c3805ffea58b6a1edbd6e23b3c1111111"
        },
        body: JSON.stringify({
            body: body
        }),
    });

    const data = await response.json();
    console.log(data);
}

// Example usage
setAdPost(123, 1001, 'Your ad body here');
</pre>