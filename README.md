# java-project
import java.util.Random;
import java.util.Scanner;

/**
 * A simple command-line number guessing game.
 * The program generates a random number between 1 and 100,
 * and the user has a limited number of attempts to guess it.
 */
public class NumberGuessingGame {

    public static void main(String[] args) {

        // --- 1. Setup ---
        
        // Constants for the game
        final int MIN_RANGE = 1;
        final int MAX_RANGE = 100;
        final int MAX_ATTEMPTS = 10;

        // Create instances of Scanner and Random
        Scanner scanner = new Scanner(System.in);
        Random random = new Random();

        // Generate the random number for the user to guess
        int numberToGuess = random.nextInt(MAX_RANGE - MIN_RANGE + 1) + MIN_RANGE;

        // Game variables
        int attempts = 0;
        boolean hasGuessedCorrectly = false;

        // --- 2. Welcome Message ---
        System.out.println("--- Welcome to the Number Guessing Game! ---");
        System.out.println("I have selected a number between " + MIN_RANGE + " and " + MAX_RANGE + ".");
        System.out.println("You have " + MAX_ATTEMPTS + " attempts to guess it.");
        System.out.println("----------------------------------------------");

        // --- 3. Main Game Loop ---
        
        // Loop continues as long as the user has attempts left AND has not guessed correctly
        while (attempts < MAX_ATTEMPTS && !hasGuessedCorrectly) {
            
            System.out.print("Enter your guess (" + (attempts + 1) + "/" + MAX_ATTEMPTS + "): ");
            
            // Try-catch block to handle non-integer input
            try {
                int userGuess = scanner.nextInt();
                attempts++; // Increment the attempt counter

                // --- 4. Check the Guess ---
                if (userGuess < MIN_RANGE || userGuess > MAX_RANGE) {
                    System.out.println("Oops! Your guess must be between " + MIN_RANGE + " and " + MAX_RANGE + ".");
                
                } else if (userGuess < numberToGuess) {
                    System.out.println("Too low! Try a higher number.");
                
                } else if (userGuess > numberToGuess) {
                    System.out.println("Too high! Try a lower number.");
                
                } else {
                    // The guess is correct
                    hasGuessedCorrectly = true;
                    System.out.println("Congratulations! You guessed the number!");
                }
                
            } catch (java.util.InputMismatchException e) {
                // If the user entered something that's not a number (e.g., "abc")
                System.out.println("Invalid input. Please enter a number only.");
                scanner.next(); // Clear the bad input from the scanner
            }
        }

        // --- 5. Game Over ---
        if (hasGuessedCorrectly) {
            System.out.println("You won in " + attempts + " attempts!");
        } else {
            System.out.println("Game over! You ran out of attempts.");
            System.out.println("The correct number was: " + numberToGuess);
        }

        // Close the scanner to prevent resource leaks
        scanner.close();
    }
}
