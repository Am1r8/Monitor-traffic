# Monitor traffic

A dashboard that shows who is on your website while they're on it: the pages they open, their country and city, their browser and their system. From April 2022, with Python, Flask, SQLite and Pusher.

It follows Pusher's tutorial [Build a realtime traffic monitor using Python](https://pusher.com/tutorials/web-traffic-monitor-python), and most of the code comes from [its example](https://github.com/neoighodaro/python-pusher-traffic-monitor). The dashboard uses the SB Admin template.

## Run it

You need Python 3 and a [Pusher Channels](https://pusher.com/) account.

```
git clone https://github.com/Am1r8/Monitor-traffic
cd Monitor-traffic
pip install -r requirements.txt
python dbsetup.py
```

Put your Pusher keys in two places:

- `app.py`, near the top: app id, key, secret and cluster
- `static/js/app.js`, first lines: key and cluster only, never the secret

Then, in the same folder:

```
flask run
```

Open http://127.0.0.1:5000 as a visitor and http://127.0.0.1:5000/dashboard to watch.

## Use it on your own computer only

- The dashboard has no password. Anyone who knows the address can read it.
- It sends every visitor's IP address to [iplocate.io](https://www.iplocate.io/) to find the country and city, and it stores that address. If you use it with real visitors, tell them.

In December 2026 the pages were tested with newer versions of Flask and Pusher and without a Pusher account. The live updates weren't tested.

Amir Soleimanian
