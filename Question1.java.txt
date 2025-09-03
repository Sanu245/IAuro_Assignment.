// Question1.java
import java.util.Arrays;

public class Question1 {
    public static int minContainers(int[] shipments, int[] container_limits) {
        Arrays.sort(container_limits); // ascending
        int containerIndex = container_limits.length - 1;
        int usedContainers = 0;

        for (int shipment : shipments) {
            int remaining = shipment;
            while (remaining > 0 && containerIndex >= 0) {
                if (container_limits[containerIndex] > 0) {
                    int used = Math.min(container_limits[containerIndex], remaining);
                    remaining -= used;
                    container_limits[containerIndex] -= used;
                    if (used > 0) usedContainers++;
                }
                if (container_limits[containerIndex] == 0) containerIndex--;
            }
            if (remaining > 0) return -1; // insufficient capacity
        }
        return usedContainers;
    }

    public static void main(String[] args) {
        int[] shipments = {10, 20, 30};
        int[] container_limits = {15, 15, 20, 10};
        System.out.println("Minimum containers needed: " + minContainers(shipments, container_limits));
    }
}