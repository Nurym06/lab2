//#include <iostream> 
//
//using namespace std;
//
//
//
//int main() {
//
//    int a, b;
//
//    cin >> a >> b;
//
//    if (a > b) cout << a;
//
//    else cout << b;
//
//    return 0;
//
//}
//
//
///////////
//
//
//#include <iostream> 
//
//using namespace std;
//
//
//
//int main() {
//
//    int a;
//
//    cin >> a;
//
//    if (a % 2 == 0) cout << "Jup";
//
//    else cout << "Tak";
//
//    return 0;
//
//}
//
/////////////
//
//
//#include <iostream> 
//
//using namespace std;
//
//
//
//int main() {
//
//    int n, s = 0;
//
//    cin >> n;
//
//    for (int i = 1; i <= n; i++) s += i;
//
//    cout << s;
//
//    return 0;
//
//}
//
///////////
//
//
//Берілген N саны үшін 1 - ден 10 - ға дейін көбейту кестесін шығару.
//
//#include <iostream> 
//
//using namespace std;
//
//
//
//int main() {
//
//    int n;
//
//    cin >> n;
//
//    for (int i = 1; i <= 10; i++) cout << n << " * " << i << " = " << n * i << endl;
//
//    return 0;
//
//}
//
//
///////
//
//#include <iostream> 
//
//using namespace std;
//
//
//
//int main() {
//
//    int n, f = 1;
//
//    cin >> n;
//
//    for (int i = 1; i <= n; i++) f *= i;
//
//    cout << f;
//
//    return 0;
//
//}
///////
//
//
//#include <iostream> 
//
//#include <string> 
//
//using namespace std;
//
//
//
//int main() {
//
//    string s;
//
//    getline(cin, s);
//
//    int c = 0;
//
//    string d = "aeiouAEIOU";
//
//    for (int i = 0; i < s.size(); i++)
//
//        if (d.find(s[i]) != string::npos) c++;
//
//    cout << c;
//
//    return 0;
//
//}
//
/////
//
//
//
//
//#include <iostream> 
//
//#include <string> 
//
//using namespace std;
//
//
//
//int main() {
//
//    string s;
//
//    getline(cin, s);
//
//    for (int i = s.size() - 1; i >= 0; i--) cout << s[i];
//
//    return 0;
//
//}
//
//
///////
//
//
//#include <iostream> 
//
//#include <vector> 
//
//using namespace std;
//
//
//
//int main() {
//
//    int n;
//
//    cin >> n;
//
//    vector<int> a(n);
//
//    for (int i = 0; i < n; i++) cin >> a[i];
//
//    int m = a[0];
//
//    for (int i = 1; i < n; i++) if (a[i] > m) m = a[i];
//
//    cout << m;
//
//    return 0;
//
//}
//
//
///////
//
//
//
//
//#include <iostream> 
//
//#include <vector> 
//
//using namespace std;
//
//
//
//int main() {
//
//    int n, s = 0;
//
//    cin >> n;
//
//    vector<int> a(n);
//
//    for (int i = 0; i < n; i++) {
//
//        cin >> a[i];
//
//        s += a[i];
//
//    }
//
//    cout << s;
//
//    return 0;
//
//}
//
//
//
//////
//
//
//
//#include <iostream> 
//
//#include <vector> 
//
//using namespace std;
//
//
//
//int main() {
//
//    int n, x;
//
//    cin >> n;
//
//    vector<int> a(n);
//
//    for (int i = 0; i < n; i++) cin >> a[i];
//
//    cin >> x;
//
//    bool f = false;
//
//    for (int i = 0; i < n; i++) if (a[i] == x) f = true;
//
//    if (f) cout << "Bar";
//
//    else cout << "Joq";
//
//    return 0;
//
//}
