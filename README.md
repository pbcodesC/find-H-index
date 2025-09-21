# find-H-index
my 22 day gfg 160 days challange soln

int hIndex_sort(vector<int>& citations) {
    int n = citations.size();
    sort(citations.begin(), citations.end(), greater<int>());
    int h = 0;
    for (int i = 0; i < n; i++) {
        if (citations[i] >= i + 1) {
            h = i + 1;
        } else {
            break;
        }
    }
    return h;
}
int hIndex_bucket(const vector<int>& citations) {
    int n = citations.size();
    vector<int> freq(n + 1, 0);
    for (int c : citations) {
        if (c >= n) freq[n]++;
        else freq[c]++;
    }
    int count = 0;
    for (int h = n; h >= 0; h--) {
        count += freq[h];
        if (count >= h) return h;
    }
    return 0;
}

