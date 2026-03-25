# Maximum-Sum-Subarray-of-Size-K

You are given an array of n integers. Your task is to find the maximum possible sum among all contiguous subarrays of size exactly k.

#include <bits/stdc++.h>
using namespace std;

int main() {
    int n, k;
    cin >> n >> k;

    vector<long long> a(n);
    for (int i = 0; i < n; i++) cin >> a[i];

    long long window_sum = 0;

    // first window
    for (int i = 0; i < k; i++)
        window_sum += a[i];

    long long max_sum = window_sum;

    // slide window
    for (int i = k; i < n; i++) {
        window_sum += a[i] - a[i - k];
        max_sum = max(max_sum, window_sum);
    }

    cout << max_sum;
}
