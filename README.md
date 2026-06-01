<section class="contact">
  <h2>Get in Touch</h2>
  <p>Website Developer & Content Creator based in Kenya</p>

  <div class="contact-info">
    <p><strong>Mobile:</strong> 
      <a href="tel:+254118391805">+254 118 391 805</a>
    </p>
    <p><strong>WhatsApp:</strong> 
      <a href="https://wa.me/254118391805" target="_blank">Chat on WhatsApp</a>
    </p>
    <p><strong>Email:</strong> 
      <a href="mailto:your@email.com">your@email.com</a>
    </p>
  </div>

  <form action="/submit-form" method="POST" class="contact-form">
    <label for="name">Name</label>
    <input type="text" id="name" name="name" required>

    <label for="email">Email</label>
    <input type="email" id="email" name="email" required>

    <label for="phone">Phone</label>
    <input type="tel" id="phone" name="phone" value="+254118391805">

    <label for="message">Message</label>
    <textarea id="message" name="message" rows="4" required></textarea>

    <button type="submit">Send Message</button>
  </form>
</section>

<style>
.contact { max-width: 600px; margin: 40px auto; padding: 20px; }
.contact-info p { margin: 8px 0; }
.contact-form { display: flex; flex-direction: column; gap: 12px; margin-top: 20px; }
.contact-form input, .contact-form textarea, .contact-form button {
  padding: 10px; border: 1px solid #ccc; border-radius: 6px;
}
.contact-form button { background: #111; color: #fff; cursor: pointer; }
.contact a { color: #0a66c2; text-decoration: none; }
</style>![Uploading 1000014673.jpg…]()
