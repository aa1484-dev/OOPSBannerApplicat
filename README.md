import java.util.HashMap;

/**
 * OOPSBannerApp - UC8
 * Use Map for Character Patterns and Render via Function
 * This application retrieves and displays the "OOPS" banner using a HashMap
 * to enhance code organization and modularity.
 */
public class OOPSBannerApp {

    /**
     * Creates a HashMap containing ASCII art patterns for supported characters.
     * Each character maps to a String array representing its rows.
     */
    public static HashMap<Character, String[]> createCharacterMap() {
        // Create a HashMap to store character patterns
        HashMap<Character, String[]> charMap = new HashMap<>();

        // Populate charMap with patterns for 'O', 'P', and 'S'
        charMap.put('O', new String[] {
            "  *** ",
            " * * ",
            "* *",
            "* *",
            "* *",
            " * * ",
            "  *** "
        });
        
        charMap.put('P', new String[] {
            "***** ",
            "* * ",
            "* * ",
            "***** ",
            "* ",
            "* ",
            "* "
        });
        
        charMap.put('S', new String[] {
            " **** ",
            "* * ",
            "* ",
            " **** ",
            "     * ",
            "* * ",
            " **** "
        });

        return charMap;
    }

    /**
     * Displays a banner message using the provided character map.
     * It iterates through rows and concatenates patterns horizontally.
     */
    public static void displayBanner(String message, HashMap<Character, String[]> charMap) {
        // Getting pattern height; assuming all patterns have the same height
        int patternHeight = charMap.get('O').length;

        // Loop through each line (row) of the pattern height
        for (int line = 0; line < patternHeight; line++) {
            StringBuilder sb = new StringBuilder(); // For efficient string concatenation
            
            // Loop through each character in the message
            for (char ch : message.toCharArray()) {
                String[] pattern = charMap.get(ch);
                if (pattern != null) {
                    sb.append(pattern[line]).append(" "); // Adding space between characters
                }
            }
            System.out.println(sb.toString());
        }
    }

    /**
     * Main entry point of the application.
     * Initializes the map and displays the "OOPS" banner.
     */
    public static void main(String[] args) {
        HashMap<Character, String[]> charMap = createCharacterMap();
        String message = "OOPS";

        displayBanner(message, charMap);
    }
}
