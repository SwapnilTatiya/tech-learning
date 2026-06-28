# Segment Trees

A tree structure for efficient range queries and point updates on arrays.
- Build: `O(n)`
- Query: `O(log n)`
- Update: `O(log n)`
- Space: `O(4n)` — safe upper bound for tree array size

---

## Core Concepts

### Tree layout (0-indexed nodes)

```
     10  [0]
   3[1]    7[2]
1[3] 2[4] 3[5] 4[6]

Array: [1, 2, 3, 4]
Root node = 0
Left child of node i  = 2*i + 1
Right child of node i = 2*i + 2
```

### Build

Recursively split array in half until leaf nodes, then merge back up.

```cpp
void build(int node, int left, int right) {
    if (left == right) { tree[node] = arr[left]; return; }
    int mid = left + (right - left) / 2;
    build(2*node+1, left, mid);
    build(2*node+2, mid+1, right);
    tree[node] = merge(tree[2*node+1], tree[2*node+2]);
}
```

### Standard Range Query

Three cases at each recursive call:
1. **No overlap** — query range and node range don't intersect → return identity element
2. **Complete overlap** — node range fully inside query range → return `tree[node]`
3. **Partial overlap** — recurse on both children and merge results

```cpp
int query(int ql, int qr, int node, int nl, int nr) {
    if (qr < nl || ql > nr) return IDENTITY;       // no overlap
    if (ql <= nl && nr <= qr) return tree[node];   // complete overlap
    int mid = nl + (nr - nl) / 2;
    return merge(query(ql, qr, 2*node+1, nl, mid),
                 query(ql, qr, 2*node+2, mid+1, nr));
}
```

### Walk-Down Query (find leftmost index satisfying a condition)

Instead of a range query, descend the tree greedily — check left child first, then right.
Used when you need to find the *first* position with a property (e.g. value ≥ threshold).

```cpp
int query(int val, int node, int nl, int nr) {
    if (nl == nr && tree[node] >= val) return nl;
    int mid = (nl + nr) / 2;
    if (tree[2*node+1] >= val)        return query(val, 2*node+1, nl, mid);
    else if (tree[2*node+2] >= val)   return query(val, 2*node+2, mid+1, nr);
    else                              return -1;
}
```

### Point Update

Walk down to the target leaf, update it, then re-merge on the way back up.

```cpp
void update(int idx, int val, int node, int nl, int nr) {
    if (idx < nl || idx > nr) return;
    if (nl == nr) { tree[node] = val; arr[idx] = val; return; }
    int mid = (nl + nr) / 2;
    update(idx, val, 2*node+1, nl, mid);
    update(idx, val, 2*node+2, mid+1, nr);
    tree[node] = merge(tree[2*node+1], tree[2*node+2]);
}
```

---

## Gotchas

- **Identity element depends on the operation** — the no-overlap return must be the identity or it corrupts the merge:
  | Operation | Identity |
  |-----------|----------|
  | OR (`\|`) | `0` |
  | AND (`&`) | `~0` (all 1s) |
  | Sum (`+`) | `0` |
  | Min       | `INT_MAX` |
  | Max       | `INT_MIN` |

- **0-indexed vs 1-indexed nodes** — root=0 uses children `2i+1`/`2i+2`; root=1 uses `2i`/`2i+1` (bit-shift friendly). Pick one and stay consistent.

- **Tree array size = 4\*n**, not 2\*n. A perfectly balanced tree needs 2\*n but actual worst case is ~4\*n depending on array size.

- **Mid calculation** — prefer `left + (right - left) / 2` over `(left + right) / 2` to avoid integer overflow on large indices.

- **Walk-down query requires the tree to store an aggregate** (e.g. max) that lets you prune branches. If `tree[left_child] < val`, you know no leaf in that subtree satisfies the condition.

- **update must sync `arr[idx]`** if you keep the original array alongside the tree — otherwise reads on `arr` go stale.

---

## Problems Solved

### 1. OR range query + point update

**Approach:** Standard segment tree, `merge = a | b`, identity = `0`.

```cpp
class SegmentTree {
    vector<int> tree, arr;
    int n;

    void build(int node, int l, int r) {
        if (l == r) { tree[node] = arr[l]; return; }
        int mid = l + (r - l) / 2;
        build(2*node+1, l, mid); build(2*node+2, mid+1, r);
        tree[node] = tree[2*node+1] | tree[2*node+2];
    }

    int query(int ql, int qr, int node, int nl, int nr) {
        if (qr < nl || ql > nr) return 0;
        if (ql <= nl && nr <= qr) return tree[node];
        int mid = nl + (nr - nl) / 2;
        return query(ql, qr, 2*node+1, nl, mid) | query(ql, qr, 2*node+2, mid+1, nr);
    }

    void update(int idx, int val, int node, int nl, int nr) {
        if (idx < nl || idx > nr) return;
        if (nl == nr) { tree[node] = val; arr[idx] = val; return; }
        int mid = (nl + nr) / 2;
        update(idx, val, 2*node+1, nl, mid); update(idx, val, 2*node+2, mid+1, nr);
        tree[node] = tree[2*node+1] | tree[2*node+2];
    }

public:
    SegmentTree(vector<int>& nums) : arr(nums), n(nums.size()), tree(4*nums.size()) {
        if (n > 0) build(0, 0, n-1);
    }
    int query(int l, int r) { return query(l, r, 0, 0, n-1); }
    void update(int idx, int val) { update(idx, val, 0, 0, n-1); }
};
```

---

### 2. Hotel Queries — leftmost hotel with capacity ≥ group size

**Problem:** Given hotels with room capacities and tourist groups, for each group find the leftmost hotel that can fit them. Reduce that hotel's capacity after assignment.

**Approach:** Max segment tree + walk-down query to find leftmost index with value ≥ threshold. After finding index, reduce capacity with point update.

**Key insight:** Because the tree stores the max of each subtree, we can prune the left subtree if its max < query value, guaranteeing we always find the *leftmost* valid hotel in O(log n).

```cpp
class SegmentTree {
    vector<int> input, tree;
    int inputSize;

    void build(int node, int l, int r) {
        if (l == r) { tree[node] = input[l]; return; }
        int mid = (l + r) / 2;
        build(2*node+1, l, mid); build(2*node+2, mid+1, r);
        tree[node] = max(tree[2*node+1], tree[2*node+2]);
    }

    // Walk-down: find leftmost index where value >= val
    int query(int val, int node, int nl, int nr) {
        if (nl == nr && tree[node] >= val) return nl;
        int mid = (nl + nr) / 2;
        if (tree[2*node+1] >= val)      return query(val, 2*node+1, nl, mid);
        else if (tree[2*node+2] >= val) return query(val, 2*node+2, mid+1, nr);
        else                            return -1;
    }

    void update(int val, int idx, int node, int nl, int nr) {
        if (nl > idx || nr < idx) return;
        if (nl == nr) { tree[node] = val; input[idx] = val; return; }
        int mid = (nl + nr) / 2;
        update(val, idx, 2*node+1, nl, mid); update(val, idx, 2*node+2, mid+1, nr);
        tree[node] = max(tree[2*node+1], tree[2*node+2]);
    }

public:
    SegmentTree(vector<int>& arr) : input(arr), inputSize(arr.size()), tree(4*arr.size()) {
        build(0, 0, inputSize-1);
    }
    int query(int val) { return query(val, 0, 0, inputSize-1); }
    void update(int reduction, int idx) {
        if (idx == -1) return;
        update(input[idx] - reduction, idx, 0, 0, inputSize-1);
    }
};

void solve() {
    int n, m; cin >> n >> m;
    vector<int> hotels(n), tourists(m);
    for (int& i : hotels) cin >> i;
    for (int& i : tourists) cin >> i;

    SegmentTree tree(hotels);
    for (auto groupSize : tourists) {
        int idx = tree.query(groupSize);
        cout << idx + 1 << " ";       // 1-indexed output
        tree.update(groupSize, idx);  // reduce capacity
    }
    cout << "\n";
}
```
