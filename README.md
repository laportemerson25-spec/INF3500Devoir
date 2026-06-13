!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta ="viewport" ="width=device-width, initial-scale=1.0">
    <title>Page d'inscription - Success Story</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <main class="container">
        <!-- Section gauche : Formulaire -->
        <section class="form-section">
            <div class="form-content">
                <h1>Ready to start your success story?</h1>
                <p class="subtitle">Signup to our website and start leafing through your favorite literature today!</p>
                
                <form action="#" method="post" class="signup-form">
                    <div class="form-group">
                        <label for="fullname">Full name</label>
                        <input type="text" id="fullname" name="fullname" placeholder="Jane Doe" required>
                    </div>
                    
                    <div class="form-group">
                        <label for=>Email</label>
                        <input type="email" id="email" name="email" placeholder="janedoe@mail.com" required>
                    </div>
                    
                    <div ="form-group">
                        <label for="interest">Area of interest</label>
                        <select id="interest" name="interest" required>
                            <option value="" disabled selected>Select your area of interest</option>
                            <option value="fiction">Fiction</option>
                            <option value="non-fiction">Non-Fiction</option>
                            <option value="science">Science</option>
                            <option value="technology">Technology</option>
                            <option value="arts">Arts</option>
                            <option value="literature">Literature</option>
                        </select>
                    </div>
                    
                    <div class="checkbox-group">
                        <input type="checkbox" id="terms" name="terms" required>
                        <label for="terms">I agree to the <a href="#" class="terms-link">Terms & Conditions</a></label>
                    </div>
                    
                    <button type="submit" class="signup-button">Sign up</button>
                </form>
            </div>
        </section>
        
        <!-- Section droite : Illustration -->
        <section class="illustration-section">
            <div class="illustration-container">
                <img src="images/illustration.jpg" alt="Femme lisant un livre avec un chat" class="illustration-image">
            </div>
        </section>
    </main>
</body>
</html>
