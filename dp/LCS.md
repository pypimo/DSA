# Longest Common Substring
- substring needs to be continuous
- so if string i,j match then dp[i][j] is dp[i-1][j-1] + 1
- else dp[i][j] is 0
- base states dp[0][0], dp[i][0], dp[0][j]
- ans is max of dp[i][j]

Construct the largest substring - just need length and end position, or I,j and then keep going I-1,j-1
```cpp
#include <algorithm>
#include <string>
#include <vector>
using namespace std;

string longestCommonSubstring(const string& a, const string& b) {
    int n = a.size(), m = b.size();
    vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));

    int bestLength = 0;
    int endIndex = 0;  // End position in a

    for (int i = 1; i <= n; ++i) {
        for (int j = 1; j <= m; ++j) {
            if (a[i - 1] == b[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1] + 1;

                if (dp[i][j] > bestLength) {
                    bestLength = dp[i][j];
                    endIndex = i;
                }
            }
            // Otherwise dp[i][j] stays 0: the substring must be contiguous.
        }
    }

    return a.substr(endIndex - bestLength, bestLength);
}

```
<img width="1024" height="574" alt="image" src="https://github.com/user-attachments/assets/e956d2ca-9a56-4b8c-a80d-64ef4dae5e13" />


# Longest Common Subsequence
- Subsequence can be discontinuous
- so if string i,j match then dp[i][j] is dp[i-1][j-1] + 1
- else dp[i][j] is max(dp[i-1][j], dp[i][j-1])
- base states dp[0][0], dp[i][0], dp[0][j]
- ans is dp[n][m]
```cpp
// or make it one based index
int longestCommonSubsequence(string text1, string text2) {
    int n = text1.size(), m = text2.size();
    vector<vector<int>> dp(n+1, vector<int>(m+1,0));
    for (int i=1; i<=n; i++) {
        for (int j=1; j<=m; j++) {
            if (text1[i-1]==text2[j-1]) dp[i][j]=1+dp[i-1][j-1];
            else dp[i][j]= max(dp[i-1][j], dp[i][j-1]);
        }
    }
    return dp[n][m];
}


longet common subsewqucne and biild the subsequence cpp

Auto
·
12:25 AM


Show reasoning
Here’s a C++ solution that finds the Longest Common Subsequence (LCS) and reconstructs one such subsequence:

#include <bits/stdc++.h>
using namespace std;

int main() {
    string a, b;
    cin >> a >> b;

    int n = a.size();
    int m = b.size();

    // dp[i][j] = LCS length of a[0..i-1] and b[0..j-1]
    vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (a[i - 1] == b[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1] + 1;
            } else {
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }

    // Reconstruct one LCS by walking backward through the table
    string lcs;
    int i = n, j = m;

    while (i > 0 && j > 0) {
        if (a[i - 1] == b[j - 1]) {
            lcs += a[i - 1];
            i--;
            j--;
        } else if (dp[i - 1][j] >= dp[i][j - 1]) {
            i--;
        } else {
            j--;
        }
    }
}
```
<img width="356" height="252" alt="image" src="https://github.com/user-attachments/assets/716d18e2-6017-473c-9918-27797ad1985c" />
