# CodeWars--Esthetic-Numbers-7-kyu---Passed
A number is Esthetic if, in any base from base2 up to base10, the absolute difference between every pair of its adjacent digits is constantly equal to 1.

num = 441 (base10)
// Adjacent pairs of digits:
// |4, 4|, |4, 1|
// The absolute difference is not constant
// 441 is not Esthetic in base10

441 in base4 = 12321
// Adjacent pairs of digits:
// |1, 2|, |2, 3|, |3, 2|, |2, 1|
// The absolute difference is constant and is equal to 1
// 441 is Esthetic in base4
Given a positive integer num, implement a function that returns an array containing the bases (as integers from 2 up to 10) in which num results to be Esthetic, or an empty array [] if no base makes num Esthetic.

Examples
10 ➞ [2, 3, 8, 10]
// 10 in base2 = 1010
// 10 in base3 = 101
// 10 in base8 = 12
// 10 in base10 = 10

23 ➞ [3, 5, 7, 10]
// 23 in base3 = 212
// 23 in base5 = 43
// 23 in base7 = 32
// 23 in base10 = 23

666 ➞ [8]
// 666 in base8 = 1232

TEST CASES:
#[cfg(test)]
mod tests {
    use rand::{thread_rng, Rng};
    use super::esthetic;
    
    fn reference_solution(num: u32) -> Vec<u8> {
        let validate = |base: &u8| -> bool {
            let bs = *base as u32;
            let mut n = num;
            let mut a = n % bs;
            while n > bs {
                n /= bs;
                let b = n % bs;
                if a.max(b) - a.min(b) != 1 { return false }
                a = b;
            }
            true
        };
        (2..=10).filter(|b| validate(b)).collect()
    }
        
    fn dotest(num: u32, expected: &[u8]) {
        let actual = esthetic(num);
        assert!(actual == expected, 
            "With num = {num}\nExpected {expected:?} but got {actual:?}")
    }

    #[test]
    fn fixed_tests() {
        dotest(10, &[2, 3, 8, 10]);
        dotest(23, &[3, 5, 7, 10]);
        dotest(666, &[8]);
        dotest(13, &[5, 6]);
        dotest(1, &[2, 3, 4, 5, 6, 7, 8, 9, 10]);
        dotest(9, &[4, 7, 9, 10]);
        dotest(74, &[]);
        dotest(740, &[4, 6, 9]);
        dotest(928, &[]);
        dotest(259259, &[9]);
        dotest(883271, &[]);
        dotest(1080898, &[7]);
        dotest(1080899, &[]);
    }
    
    #[test]
    fn random_tests() {
        let mut rng = thread_rng();
        for i in 0..100 {
            let n =
            if i < 50 {
                rng.gen_range(1..=100)
            } else if i < 80 {
                rng.gen_range(100..10_000)
            } else {rng.gen_range(10_000..=1_000_000)};
            dotest(n, &reference_solution(n));
        }
    }
}
