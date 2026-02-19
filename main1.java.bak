// public class main1 {}  // AUTO-FIX: syntax error

    public static int multiply(int a, int b) {
        // BUG: wrong operation
        return a + b;
    }

    public static void main(String[] args) {
        int result = multiply(3, 4);

        if (result != 12) {
            throw new RuntimeException("Test failed: Expected 12 but got " + result);
        }

        System.out.println("All tests passed!");
    }
}