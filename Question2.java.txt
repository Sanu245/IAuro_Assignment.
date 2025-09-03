// Question2.java
class ListNode {
    int val;
    ListNode next;
    ListNode(int val) { this.val = val; }
}

public class Question2 {
    public static boolean hasCycle(ListNode head) {
        if (head == null) return false;
        ListNode slow = head, fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            if (slow == fast) return true;
        }
        return false;
    }

    public static void main(String[] args) {
        ListNode n1 = new ListNode(20);
        ListNode n2 = new ListNode(30);
        ListNode n3 = new ListNode(40);
        ListNode n4 = new ListNode(60);
        ListNode n5 = new ListNode(80);

        n1.next = n2; n2.next = n3; n3.next = n4; n4.next = n5; n5.next = n3;
        System.out.println("Has cycle: " + hasCycle(n1));

        ListNode m1 = new ListNode(6);
        ListNode m2 = new ListNode(4);
        ListNode m3 = new ListNode(2);
        ListNode m4 = new ListNode(8);

        m1.next = m2; m2.next = m3; m3.next = m4;
        System.out.println("Has cycle: " + hasCycle(m1));
    }
}