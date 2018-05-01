<h1>Tessera API Docs</h1>
<h3>These docs are purely for reference for developers, who are needing insight into rest framework responses and requests</h3>

<h1> User </ht> 
<p>Sign in - Not SSO (Single Sign On)</p>
<p>Post/auth tokens -----> Tokens</p>

<h1> Ticket </h1> 
<p>GET /tickets ----> Ticket Response <br> -TTL <br> -ticket[] <br> -qr code </p>

<h1>Modifiy QR Code</h1> 
<p>PATCH /tickets/<id> <br> {"new-qr": true</p>

<h1>New Card</h1>
<p>POST /cards  <br> Card Response <br> might be subject to change</p> 

<h1>Delete Card</h1>
<p>DEL /cards/<card_id> </p>

<h1>Get Cards</h1> 
<p>GET /cards</p>

<h1>Get Card</h1>
<p>GET /cards/card_id</p> 

<h1>Top Up</h1>
<p>POST /topup     (Card_id, amount)</p>
