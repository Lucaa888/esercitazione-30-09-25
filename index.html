<?php

$isSubmitted = ($_SERVER['REQUEST_METHOD'] === 'POST');
?>
<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <title>Ristorante Su Misura</title>
</head>
<body>
  <h1> Ristorante Su Misura</h1>

  <?php if (!$isSubmitted): ?>
    
    <form method="post">
      <p>
        <label for="name">Il tuo nome:</label><br>
        <input type="text" id="name" name="name">
      </p>

      <p>
        <label for="dish">Il tuo piatto preferito:</label><br>
        <input type="text" id="dish" name="dish">
      </p>

      <p>Allergie alimentari:</p>
      <label><input type="checkbox" name="allergies[]" value="Glutine"> Glutine</label><br>
      <label><input type="checkbox" name="allergies[]" value="Lattosio"> Lattosio</label><br>
      <label><input type="checkbox" name="allergies[]" value="Frutta secca"> Frutta secca</label><br>
      <label><input type="checkbox" name="allergies[]" value="Crostacei"> Crostacei</label><br>

      <p><button type="submit">Invia</button></p>
    </form>

  <?php else: ?>
    
    <?php
      $name = trim($_POST['name'] ?? '');
      $dish = trim($_POST['dish'] ?? '');
      $allergies = $_POST['allergies'] ?? [];
      $ip = $_SERVER['REMOTE_ADDR'];
    ?>

    <?php if ($name): ?>
      <p>Ciao <strong><?= htmlspecialchars($name) ?></strong>, benvenuto al Ristorante Su Misura!</p>
    <?php else: ?>
      <p>Benvenuto ospite misterioso! </p>
    <?php endif; ?>

    <?php if ($dish): ?>
      <p>Hai scelto di assaggiare <strong><?= htmlspecialchars($dish) ?></strong>: lo prepareremo con cura speciale!</p>
    <?php else: ?>
      <p>Non hai indicato un piatto preferito: lasciati sorprendere dallo chef! </p>
    <?php endif; ?>

    <?php if (!empty($allergies)): ?>
      <p>Abbiamo annotato le tue allergie: <em><?= htmlspecialchars(implode(", ", $allergies)) ?></em>.</p>
    <?php else: ?>
      <p>Nessuna allergia segnalata: cucineremo con libertà e fantasia! </p>
    <?php endif; ?>

    <p><small>Curiosità digitale: la tua richiesta arriva dall’indirizzo <code><?= $ip ?></code>.</small></p>

    <p><a href="<?= $_SERVER['PHP_SELF'] ?>">Compila un nuovo modulo</a></p>
  <?php endif; ?>
</body>
</html>
