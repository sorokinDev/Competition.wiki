## Main tricks
```cpp
#include <bits/stdc++.h> //Includes all needed stl libs

using namespace std;

//Macros
#define F first
#define S second
#define PB push_back
#define MP make_pair
#define REP(i,a,b) for (int i = a; i <= b; i++)
#define SQ(a) (a)*(a)

//Type names shortening
typedef long long ll; 
typedef vector<int> vi;
typedef pair<int,int> pi;


int main() {
    ios::sync_with_stdio(0); //Faster iostream functions
    cin.tie(0);

    int x;
    while (cin >> x) { } //Unknown amount

    string s;
    getline(cin, s); //Reads full line

    int a, b;
    scanf("%d %d", &a, &b); //C reading
    printf("%d %d\n", a, b); //C writing
    
    //Working w/files
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
    
    ll y = 123456789123456789LL;
    vi myv(5);

    double d = 0.3*3+0.1, d1 = 1.0;
    printf("%.20f\n", x); // 0.99999999999999988898
    printf("%.9f\n", x);
    if (abs(d-d1) < 1e-9) { //10^-9
        // a and b are equal
    }
    
}
```