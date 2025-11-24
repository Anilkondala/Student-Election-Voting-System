## 1) Html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Student Election Voting System</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <main class="container">
    <h1>Student Election Voting System</h1>

    <form method="post" action="/cgi-bin/vote.cgi">
      <label>Voter ID
        <input name="voter_id" placeholder="Enter your Voter ID" required />
      </label>

      <label>Choose candidate
        <select name="candidate" required>
          <option value="">-- Select candidate --</option>
          <option value="Alice Johnson">Alice Johnson</option>
          <option value="Bob Singh">Bob Singh</option>
          <option value="Carol Mehta">Carol Mehta</option>
        </select>
      </label>

      <button type="submit">Cast Vote</button>
    </form>

    <section class="notes">
      <p>This demo uses a C++ CGI backend to record votes. For a production system use proper authentication, HTTPS, and a real DB.</p>
      <p><a href="/cgi-bin/vote.cgi?view=results">View current results</a></p>
    </section>
  </main>
</body>
</html>

## 2)CSS
:root{--bg:#f6f8fa;--card:#fff;--accent:#4f46e5;--muted:#6b7280}
*{box-sizing:border-box;font-family:Inter,system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial}
body{margin:0;background:var(--bg);color:#111}
.container{max-width:720px;margin:48px auto;padding:24px}
h1{font-size:1.6rem;margin-bottom:12px}
form{background:var(--card);padding:18px;border-radius:12px;box-shadow:0 6px 18px rgba(31,41,55,0.06)}
label{display:block;margin-bottom:10px;color:var(--muted);font-size:0.9rem}
input, select{display:block;width:100%;padding:10px;margin-top:6px;border-radius:8px;border:1px solid #e6e7eb}
button{margin-top:12px;padding:10px 14px;border-radius:10px;background:linear-gradient(90deg,var(--accent),#3b82f6);color:#fff;border:0;cursor:pointer}
.notes{margin-top:14px;color:var(--muted);font-size:0.9rem}

## 3) CPP
// vote.cpp
// Compile: g++ -O2 -std=c++17 -o vote.cgi vote.cpp
// Place vote.cgi in cgi-bin and chmod 755

#include <bits/stdc++.h>
#include <sys/file.h> // flock
#include <openssl/sha.h> // for SHA-256 hashing (install libssl-dev, compile with -lcrypto)
using namespace std;

string urldecode(const string &s){
    string out; out.reserve(s.size());
    for(size_t i=0;i<s.size();++i){
        if(s[i]=='+') out.push_back(' ');
        else if(s[i]=='%' && i+2<s.size()){
            int hi = isdigit(s[i+1]) ? s[i+1]-'0' : tolower(s[i+1])-'a'+10;
            int lo = isdigit(s[i+2]) ? s[i+2]-'0' : tolower(s[i+2])-'a'+10;
            out.push_back(char((hi<<4)|lo)); i+=2;
        } else out.push_back(s[i]);
    }
    return out;
}

map<string,string> parse_urlencoded(const string &data){
    map<string,string> m;
    size_t i=0;
    while(i<data.size()){
        size_t j=data.find('=',i); if(j==string::npos) break;
        string key = data.substr(i, j-i);
        size_t k=data.find('&', j+1);
        string val = (k==string::npos) ? data.substr(j+1) : data.substr(j+1, k-(j+1));
        m[urldecode(key)]=urldecode(val);
        if(k==string::npos) break;
        i=k+1;
    }
    return m;
}

string sha256(const string &s){
    unsigned char hash[SHA256_DIGEST_LENGTH];
    SHA256((unsigned char*)s.c_str(), s.size(), hash);
    ostringstream oss;
    for(int i=0;i<SHA256_DIGEST_LENGTH;i++) oss << hex << setw(2) << setfill('0') << (int)hash[i];
    return oss.str();
}

void print_html_header(){ cout<<"Content-type: text/html\r\n\r\n"; cout<<"<!doctype html><html><head><meta charset='utf-8'><meta name='viewport' content='width=device-width,initial-scale=1'><title>Voting</title><style>body{font-family:Arial;padding:20px;background:#f6f8fa} .card{background:#fff;padding:18px;border-radius:10px;max-width:720px;margin:auto;box-shadow:0 6px 18px rgba(0,0,0,0.06)} a.button{display:inline-block;margin-top:12px;padding:8px 12px;border-radius:8px;background:#3b82f6;color:#fff;text-decoration:none}</style></head><body>"; }

void print_footer(){ cout<<"</body></html>"; }

bool file_exists(const string &path){ ifstream f(path); return f.good(); }

// Add a line to a file with flock
bool append_line_locked(const string &path, const string &line){
    FILE *f = fopen(path.c_str(),"a+");
    if(!f) return false;
    int fd = fileno(f);
    if(flock(fd, LOCK_EX) != 0){ fclose(f); return false; }
    fseek(f, 0, SEEK_END);
    fwrite(line.c_str(),1,line.size(),f);
    fwrite("\n",1,1,f);
    fflush(f);
    fsync(fd);
    flock(fd, LOCK_UN);
    fclose(f);
    return true;
}

vector<pair<string,int>> tally_votes(const string &votes_file){
    map<string,int> counts;
    ifstream in(votes_file);
    string line;
    while(getline(in,line)){
        if(line.empty()) continue;
        // CSV: timestamp,voter_hash,candidate
        size_t p1 = line.find(',',0);
        size_t p2 = line.find(',', p1+1);
        string candidate = (p2!=string::npos) ? line.substr(p2+1) : "";
        if(!candidate.empty()) counts[candidate]++;
    }
    vector<pair<string,int>> out;
    for(auto &kv : counts) out.push_back(kv);
    sort(out.begin(), out.end(), [](auto &a, auto &b){ return a.second > b.second; });
    return out;
}

int main(){
    // Ensure storage files exist
    const string voters_file = "/var/www/html/data/voters.csv";
    const string votes_file  = "/var/www/html/data/votes.csv";
    system(("mkdir -p /var/www/html/data && touch "+voters_file+" "+votes_file).c_str());

    const char* method = getenv("REQUEST_METHOD");
    if(!method) method = "GET";

    if(string(method) == "GET"){
        const char* query = getenv("QUERY_STRING");
        string qs = query ? string(query) : "";
        map<string,string> q = parse_urlencoded(qs);
        if(q.count("view") && q["view"]=="results"){
            print_html_header();
            cout<<"<div class='card'><h2>Current Results</h2>";
            auto tall = tally_votes(votes_file);
            if(tall.empty()) cout<<"<p>No votes yet.</p>";
            else {
                cout<<"<table style='width:100%;border-collapse:collapse'><thead><tr><th style='text-align:left'>Candidate</th><th style='text-align:right'>Votes</th></tr></thead><tbody>";
                for(auto &p: tall){
                    cout<<"<tr><td style='padding:6px 0'>"<<p.first<<"</td><td style='padding:6px 0;text-align:right'>"<<p.second<<"</td></tr>";
                }
                cout<<"</tbody></table>";
            }
            cout<<"<a class='button' href='/'>Back</a></div>";
            print_footer();
            return 0;
        }
        // otherwise redirect to root
        cout<<"Status: 303 See Other\r\nLocation: /\r\n\r\n";
        return 0;
    }

    // POST handling: read body
    long length = 0;
    const char* clen = getenv("CONTENT_LENGTH");
    if(clen) length = strtol(clen,nullptr,10);
    string body;
    if(length>0){
        body.resize(length);
        cin.read(&body[0], length);
    }

    auto form = parse_urlencoded(body);
    string voter_id = form.count("voter_id") ? form["voter_id"] : "";
    string candidate = form.count("candidate") ? form["candidate"] : "";

    print_html_header();
    cout<<"<div class='card'><h2>Vote status</h2>";

    if(voter_id.empty() || candidate.empty()){
        cout<<"<p style='color:#b91c1c;'>Error: Missing voter ID or candidate.</p>";
        cout<<"<a class='button' href='/'>Back</a></div>";
        print_footer();
        return 0;
    }

    // Hash the voter id
    string vhash = sha256(voter_id);

    // Check if already voted
    bool already = false;
    {
        ifstream vf(voters_file);
        string line;
        while(getline(vf,line)){
            if(line==vhash){ already = true; break; }
        }
    }

    if(already){
        cout<<"<p style='color:#b91c1c;'>You have already voted. Duplicate votes are not allowed.</p>";
        cout<<"<a class='button' href='/'>Back</a></div>";
        print_footer();
        return 0;
    }

    // Record vote (append to votes.csv and add voter hash to voters.csv) with locking
    // votes.csv format: timestamp,voter_hash,candidate
    auto t = chrono::system_clock::to_time_t(chrono::system_clock::now());
    ostringstream rec;
    rec << t << "," << vhash << "," << candidate;
    bool ok1 = append_line_locked(votes_file, rec.str());
    bool ok2 = append_line_locked(voters_file, vhash);

    if(ok1 && ok2) {
        cout<<"<p style='color:green;'>Thank you — your vote for <strong>"<<candidate<<"</strong> has been recorded.</p>";
    } else {
        cout<<"<p style='color:#b91c1c;'>Error: Unable to record vote. Try again later.</p>";
    }
    cout<<"<a class='button' href='/'>Back</a></div>";
    print_footer();
    return 0;
}
