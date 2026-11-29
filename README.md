# Online-voting-system-
One person one vote 
Step1 

CREATE TABLE voters (
  voter_id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100),
  aadhaar VARCHAR(12) UNIQUE,
  fingerprint_id VARCHAR(100) UNIQUE,
  has_voted BOOLEAN DEFAULT FALSE
);

CREATE TABLE candidates (
  candidate_id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100),
  party VARCHAR(100),
  votes INT DEFAULT 0
);

INSERT INTO candidates (name, party) VALUES ('Rahul Sharma', 'Party A'), ('Priya Singh', 'Party B');

CREATE TABLE votes (
  vote_id INT AUTO_INCREMENT PRIMARY KEY,
  voter_id INT,
  candidate_id INT
);
STEP 2: File 1 - http://DBConnection.java
import java.sql.*;
public class DBConnection {
    public static Connection getConnection() {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            return DriverManager.getConnection(
                "jdbc:mysql://localhost:3306/voting_db", "root", "");
        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }
    }
}
STEP 3: File 2 - http://VoterRegistration.java
import javax.swing.*;
import java.awt.event.*;
import java.sql.*;

public class VoterRegistration extends JFrame {
    JTextField nameField, aadhaarField, fingerField;

    VoterRegistration() {
        setTitle("Voter Registration - Biometric");
        setSize(400, 300);
        setLayout(null);

        JLabel l1 = new JLabel("Name:"); l1.setBounds(30,30,100,30); add(l1);
        nameField = new JTextField(); nameField.setBounds(150,30,200,30); add(nameField);

        JLabel l2 = new JLabel("Aadhaar No:"); l2.setBounds(30,80,100,30); add(l2);
        aadhaarField = new JTextField(); aadhaarField.setBounds(150,80,200,30); add(aadhaarField);

        JLabel l3 = new JLabel("Fingerprint ID:"); l3.setBounds(30,130,120,30); add(l3);
        fingerField = new JTextField(); fingerField.setBounds(150,130,200,30); add(fingerField);

        JButton b = new JButton("Register"); b.setBounds(150,190,100,30); add(b);

        b.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                try {
                    Connection con = DBConnection.getConnection();
                    String sql = "INSERT INTO voters(name, aadhaar, fingerprint_id) VALUES(?,?,?)";
                    PreparedStatement ps = con.prepareStatement(sql);
                    ps.setString(1, nameField.getText());
                    ps.setString(2, aadhaarField.getText());
                    ps.setString(3, fingerField.getText());
                    ps.executeUpdate();
                    JOptionPane.showMessageDialog(null, "Voter Registered Successfully!");
                } catch(Exception ex) {
                    JOptionPane.showMessageDialog(null, "Aadhaar or Fingerprint already exists!");
                }
            }
        });
        setVisible(true);
    }
    public static void main(String[] args) { new VoterRegistration(); }
}
STEP 4: File 3 - http://VotingSystem.java (Main Logic)
import javax.swing.*;
import java.awt.event.*;
import java.sql.*;

public class VotingSystem extends JFrame {
    JTextField fingerField;
    JComboBox<String> candidateBox;

    VotingSystem() {
        setTitle("Secure Voting - Biometric Verification");
        setSize(500, 350);
        setLayout(null);

        JLabel l1 = new JLabel("Enter Fingerprint ID:"); l1.setBounds(30,30,150,30); add(l1);
        fingerField = new JTextField(); fingerField.setBounds(200,30,200,30); add(fingerField);

        JLabel l2 = new JLabel("Select Candidate:"); l2.setBounds(30,90,150,30); add(l2);
        candidateBox = new JComboBox<>(); candidateBox.setBounds(200,90,200,30); add(candidateBox);
        loadCandidates();

        JButton voteBtn = new JButton("Verify & Vote"); voteBtn.setBounds(150,160,150,40); add(voteBtn);

        voteBtn.addActionListener(e -> castVote());
        setVisible(true);
    }

    void loadCandidates() {
        try {
            Connection con = DBConnection.getConnection();
            ResultSet rs = con.createStatement().executeQuery("SELECT * FROM candidates");
            while(rs.next()) {
                candidateBox.addItem(rs.getInt("candidate_id") + " - " + rs.getString("name"));
            }
        } catch(Exception ex) {}
    }

    void castVote() {
        String fingerprint = fingerField.getText();
        try {
            Connection con = DBConnection.getConnection();
            // 1. Biometric Verification
            PreparedStatement ps = con.prepareStatement("SELECT * FROM voters WHERE fingerprint_id=?");
            ps.setString(1, fingerprint);
            ResultSet rs = ps.executeQuery();

            if(!rs.next()) {
                JOptionPane.showMessageDialog(null, "Biometric Verification Failed! Invalid Fingerprint.");
                return;
            }
            if(rs.getBoolean("has_voted")) {
                JOptionPane.showMessageDialog(null, "You have already voted!");
                return;
            }

            int voterId = rs.getInt("voter_id");
            int candidateId = Integer.parseInt(candidateBox.getSelectedItem().toString().split(" - ")[0]);

            // 2. Cast Vote
            con.createStatement().executeUpdate("INSERT INTO votes(voter_id, candidate_id) VALUES("+voterId+","+candidateId+")");
            con.createStatement().executeUpdate("UPDATE candidates SET votes=votes+1 WHERE candidate_id="+candidateId);
            con.createStatement().executeUpdate("UPDATE voters SET has_voted=true WHERE voter_id="+voterId);

            JOptionPane.showMessageDialog(null, "Vote Cast Successfully! Thank you.");

        } catch(Exception ex) { ex.printStackTrace(); }
    }
    public static void main(String[] args) { new VotingSystem(); }
}
STEP 5: How to Run

1. Install MySQL and create tables (Step 1)
2. Add `mysql-connector-j.jar` to your NetBeans/Eclipse project
3. First run `VoterRegistration.java` and register 2-3 voters (e.g., Fingerprint IDs: FP101, FP102)
4. Then run `VotingSystem.java` to vote

*
