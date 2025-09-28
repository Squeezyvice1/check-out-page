<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8" />
    <title>Checkout Page</title>
</head>

<body>
  <h1>Checkout</h1>
  <section>
  <h2>Your Cart</h2>
    <img src="https://cdn.freecodecamp.org/curriculum/labs/cube.jpg" alt="Magic Cube">
  </section>
        
  <section>
  <h2>Payment Information</h2>
  <form> 
  <label for="card-name">Insert your name</label>
  <input id="card-name" type="text" name="card-name" placeholder="Ex. John Davis">
            
  <p>Please use only numbersfor the format</p>
  <label for="card-number">Insert card number<span aria-hidden="true" class="mandatory">*</span></label>
  <input id="card-number" name="card-number" type="text" aria-required="true" placeholder="Ex. 12405836" required="">
  <p id+="card-number-help">card number help </p> <input id="card-number-help">043
  <label for="expiration-date">Insert Expiration Date<span class="mandatory" aria-hidden="true">*</span></label>
  <input id="expiration-date" name="expiration-date" type="date" aria-required="true" required="">
  </form>

  </section>
</body>

</html>``
