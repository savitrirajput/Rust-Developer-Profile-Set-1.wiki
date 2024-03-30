Welcome to the Rust-Developer-Profile-Set-1 wiki!
fn is_palindrome(s: &str) -> bool {
    s.chars().eq(s.chars().rev())
}

fn main() {
    let test_string = "level";
    println!("Is '{}' a palindrome? {}", test_string, is_palindrome(test_string));
}
