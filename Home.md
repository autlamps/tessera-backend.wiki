<h1>Tessera User API Docs</h1>
<h3>These docs are purely for reference for developers, who are needing insight into rest framework responses and requests</h3>

<h1> User </ht> 
<p>Sign in - Not SSO (Single Sign On)</p>
<p>Post/auth tokens -----> Tokens <br> json Response:</p>

<h1> Ticket </h1> 
<p>GET /tickets ----> Ticket Response <br> -TTL <br> -ticket[] <br> -qr code <br> json Response: </p>

<h1>Modifiy QR Code</h1> 
<p>PATCH /tickets/<id> <br> {"new-qr": true <br> json Response:</p>

<h1>New Card</h1>
<p>POST /cards  <br> Card Response <br> might be subject to change <br> json Response:</p> 

<h1>Delete Card</h1>
<p>DEL /cards/<card_id> <br> json Response: </p>

<h1>Get Cards</h1> 
<p>GET /cards <br> json Response:</p>

<h1>Get Card</h1>
<p>GET /cards/card_id <br> json Response:</p> 

<h1>Top Up</h1>
<p>POST /topups     (Card_id, amount) <br> json Response: </p>

<h1>Get Topup</h1> 
<p>GET /topups <br> json Response:</p>

<h1>Get Trip History</h1>
<p>GET /trips <br> json Response:</p>

<h1>Get Announcements</h1>
<p>GET /announcements <br> json Response:</p>

<h1>Add Push Notifications</h1> 
<p>POST /notifications <br> json Response </p>

