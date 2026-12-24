# Frequency-of-Character-of-a-String
package String;

public class FrequencyofCharacter {
    public static void main(String[] args) {
        String s ="apple";
        char target='p';
        int count=0;
        for(int i=0;i<s.length();i++) {
            char ch = s.charAt(i);

            if (ch == target) {
                count++;
            }
        }
        System.out.println(count);
    }
}
