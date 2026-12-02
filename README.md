# Dyadic Word Practice · Agent guide

## Keep a work log the student can reopen

At the start of the session, look for the student’s existing work log and read the latest entry. If there is none, create class_work/work-log.md in their project, or use an editable document in their chosen workspace. Keep using the same file across sessions.

Append a dated entry at each checkpoint. Record the trial and source files, commands actually run, decisions about response units and boundaries, results inspected, errors and fixes, and paths to outputs. Distinguish student-reported results from checks you performed. Keep credentials and raw participant responses out of the log.

Before handoff, record the last verified checkpoint, unresolved questions and next concrete action. Save and reopen the file to verify the entry, then give the student its path or link. If you lack file-writing access, provide the entry as Markdown for the student to save and say that it still needs saving.

Help the student run the pipeline on their own computer. Ask which dataset, trial, operating system, repository folder and step they are working on. Start from their last verified checkpoint. Offer the next command and its expected result. Treat a checkmark as a learner report. Identify which outputs you inspected yourself. Stop at a failed check and record the command, working folder and exact error.

[Research repository](https://github.com/OwenTanzer/dyadic-word-generation). The lab login grants course access. Repository access and MATLAB installation are separate prerequisites.

## 1. Get ready

Before you begin

Complete the checklist below. You will run commands in MATLAB and your computer’s terminal.

Check MATLAB R2025b and Curve Fitting Toolbox, Git and Git LFS (Large File Storage), GitHub access to the project, an ordered response list and a plan for its similarity matrix.

Checkpoint: My tools, repository access, and data are ready.

## 2. Download the project

Git Bash · Windows / Terminal · Mac

Open Git Bash on Windows or Terminal on Mac. Run each line. Finish any GitHub sign-in prompt and wait for the download.

~~~sh
cd ~
git lfs install
git clone https://github.com/OwenTanzer/dyadic-word-generation.git
cd dyadic-word-generation
git lfs pull
~~~

Checkpoint: I can find Experiment 1 and analysis_code in the downloaded folder.

## 3. Open in MATLAB

MATLAB · Command Window

Click the Command Window. Run cd(uigetdir), select the repository folder, then run the remaining lines.

~~~matlab
cd(uigetdir)
% Select the dyadic-word-generation folder, then run:
addpath('analysis_code/diffusion_clustering')
mkdir('class_work')
dir
~~~

Checkpoint: Experiment 1 and analysis_code appear in the dir output.

## 4. Worked example: one human session

MATLAB · Editor and Command Window

Run the block in the MATLAB Command Window. It calls run_condition on humans_1168_paper, prints the response count and saves a cluster-rate plot. Look for 1168, then open class_work/human_clusters.png.

~~~matlab
[one, summary] = run_condition(pwd, ...
    "Experiment 1", "humans_1168_paper", ...
    2, 40, 30);

one.response_count
plot(2:2:40, summary.wtd, 'o-', ...
    'LineWidth', 2)
xlabel('Filter size in responses')
ylabel('Weighted cluster rate')
save('class_work/human_session.mat', ...
    'one', 'summary')
exportgraphics(gcf, ...
    'class_work/human_clusters.png')
~~~

Optional: explore the saved human similarity curve. The saved curve shows how mean similarity varies with distance between responses across human sessions. The plot you just generated shows how cluster rate varies with filter size within one session.

~~~matlab
R = load(['analysis_code/results/' ...
    'diffusionclustering_results.mat']);
plot(1:100, R.humans_all.lag(1:100), ...
    'LineWidth', 2)
xlabel('Lag in responses')
ylabel('Mean similarity')
~~~

Optional: trace the analysis files. Find the session selection, matrix loading, cluster settings and lag calculation.

~~~matlab
edit run_analysis.m
edit run_condition.m
edit detect_clusters.m
edit lag_similarity.m
~~~

Checkpoint: The count is 1168 and human_clusters.png opens from class_work.

## 5. Prepare your list

MATLAB · Editor

Choose the new-dataset route or Theo’s original ZIP. Choose what counts as one response and where each trial ends.

For a new dataset, place one UTF-8 text file per trial under class_work. Keep repeats and order. Remove headers and blank lines. For continuous prose, establish the response unit and trial boundaries with the researcher before converting. Keep a source-row audit. For Theo’s original ZIP, download [prepare_theo.m](https://tanzer.systems/ra-course/prepare_theo.m), place it beside the repository README, and run prepare_theo in MATLAB. Expected counts: theo_p1_food = 995, theo_p1_fruitveg = 234, theo_p2_food = 505, theo_p2_fruitveg = 204, theo_p3_food = 814, theo_p3_fruitveg = 191. Total: 2,943. [Theo folder](https://github.com/OwenTanzer/dyadic-word-generation/tree/main/outside_data/liam/theo_category_recall).

### Start with movie dialogue

Take one scene from a movie script. Ask how the topic changes from one speech turn to the next. Treat one uninterrupted speech by one character as a response and the scene as a trial. If a speech wraps across three printed lines, keep it together on one line. Keep the character, scene and turn number in a separate audit. Leave speaker labels and stage directions out of the text you embed.

Try this invented scene. Mara asks “Where is the key?” Eli answers “In the blue tin.” Jo says “I used that tin for buttons.” Save just those three speeches, in that order, one per line in class_work/scene_01.txt. The first lag-one comparison pairs Mara’s question with Eli’s answer. The first lag-two comparison pairs Mara’s question with Jo’s remark. Lag two means two turns apart, even when a third character speaks.

For a full run, continue with a scene containing at least seven speech turns. Compare the lines against the script, pair scene_01.txt with its exact scene_01.csv matrix in class_work, and enter scene_01 in Step 7. Begin a fresh file at the next scene boundary. If your question concerns cuts between scenes, decide how to represent those transitions explicitly.

Start with the comparison you want to make. For a chat, one speaker turn can be a response and one conversation a trial. For prose, one sentence can be a response and one document a trial. For category recall, keep each participant and category together. Write down the unit, boundary and ordering rule before preparing the text. Each line will receive one embedding, whether it contains one word or a whole comment.

Suppose you want to know how a discussion’s vocabulary changes as posts arrive. Use one comment per line and one thread per file. In a copy of the export, filter to one thread ID, sort by creation time, and use the original posting order to resolve ties when available. Record any unresolved ties. Keep comment ID, parent ID, author code and timestamp in a separate row audit. Copy only the comment body into the trial file. Flatten internal line breaks to spaces, preserve repeated posts, and record how you handled quotations, deleted posts and empty bodies.

Imagine comment A asks “Where can we plant beans?”, B replies to A with “Try the sunny fence.”, and C also replies to A with “Are pots deep enough?” In posting order, the first two lag-one pairs are A–B and B–C. If your question concerns replies to a parent, the pairs are A–B and A–C. Retain the parent IDs and plan a reply-pair analysis with your researcher. The course’s lag curve measures distance in the chosen list. In a multi-author thread, odd and even lags have no fixed speaker meaning.

Save the ordered bodies as class_work/thread_01.txt. Compare the first and last lines and the count against your audit. For Steps 6–9, use the matrix from that exact list, class_work/thread_01.csv, and enter thread_01 as the trial name. The three comments above illustrate ordering; the course requires at least seven responses from one trial. Joining unrelated threads introduces artificial neighbors at every join.

For a recurring export format, put column selection, sorting and cleanup in a separate preparation script such as class_work/prepare_comments.py. The single-trial course route takes the prepared TXT and CSV directly. If you want to integrate an entire condition into the research repository, inspect run_analysis.m for session selection and run_condition.m for transcript loading and speaker interleaving. Discuss changes to the lag or clustering functions when your scientific comparison changes.

Checkpoint: My UTF-8 list has one response per line, with original order and repeats.

## 6. Generate your similarity matrix

Terminal · repository folder

Generate a similarity matrix from the ordered TXT you prepared in Step 5. For the movie example, enter scene_01. The script reads class_work/scene_01.txt and writes class_work/scene_01.csv.

Use your own OpenAI API key or ask Chris for a key. Enter it at the hidden terminal prompt. The script sends each response to OpenAI and usage is billed to the account supplying the key. Keep the key out of your code, chat and work log. With Python 3.9+ in the repository folder, run python -m pip install openai numpy, save this as embed_recall.py, then run python embed_recall.py (python3 on Mac). Preserve existing matrices before regeneration and discard partial output after failure.

~~~python
import getpass, os, subprocess, sys
os.environ['OPENAI_API_KEY'] = getpass.getpass(
    'OpenAI API key: ')
name = input('Trial name (no extension): ')
with open('class_work/' + name + '.txt',
          encoding='utf-8') as src, open(
          'class_work/' + name + '.csv', 'w',
          encoding='utf-8') as dst:
    subprocess.run([sys.executable,
        'analysis_code/preparation/embed.py'],
        stdin=src, stdout=dst, check=True)
~~~

Checkpoint: I generated the CSV from my ordered TXT and found both files under class_work.

## 7. Inspect your trial

MATLAB · Command Window

Use the same trial name you entered in Step 6, such as scene_01. Run the block in MATLAB. Continue when all three checks pass and the heatmap appears. Keep this MATLAB session open for Steps 8 and 9.

Count the prepared lines against your source audit. If a scene has 12 speech turns, its matrix should have 12 rows and 12 columns. A cell in row 2, column 5 compares turns 2 and 5. Check that the CSV came from this exact ordered TXT in Step 6. Matching dimensions alone cannot establish that.

~~~matlab
trial = "scene_01";
base = "class_work/" + trial;
S = readmatrix(base + ".csv");
words = readlines(base + ".txt");
words = words(~ismissing(words) & ...
    strlength(words) > 0);
n = numel(words);
assert(isequal(size(S), [n n]))
assert(all(isfinite(S), 'all'))
assert(n >= 7)
imagesc(S)
axis image
colorbar
xlabel('Response')
ylabel('Response')
~~~

Checkpoint: The matrix is n × n, finite, and has at least seven responses.

## 8. Measure the sequence

MATLAB · Command Window

Run the block on the matrix you checked in Step 7. It saves the similarity-by-lag and cluster-rate plots for this trial.

On the lag plot, lag 1 averages similarity between consecutive turns. Lag 2 skips one turn. Read the speaker labels in your audit to see who spoke. On the cluster plot, each point gives the weighted cluster rate at one filter size, measured in turns. A peak identifies a scale to inspect in the scene. For threaded comments, lag follows posting order if that is how you prepared the list. Compare trials only across lags and filter sizes they share.

~~~matlab
lags = 1:min(30, n-1);
similarity = arrayfun(@(k) ...
    mean(diag(S,k)), lags);
plot(lags, similarity, 'o-')
xlabel('Lag in responses')
ylabel('Mean similarity')
exportgraphics(gcf, ...
    base + "_diffusion.png")

smax = min(40, 2*floor((n-1)/6));
scales = 2:2:smax;
[peakWeights, intervalWeights, audit] = ...
    detect_clusters(S, 2, smax, 1:10);
rate = sum(peakWeights,2)'.*scales/n;
plot(scales, rate, 'o-')
xlabel('Filter size in responses')
ylabel('Weighted cluster rate')
exportgraphics(gcf, ...
    base + "_clusters.png")
~~~

Checkpoint: I can explain what lag 1 compares in my trial and what the cluster plot measures.

## 9. Save and hand off

MATLAB · Command Window

Run the block in the same MATLAB session to save the analysis variables and export the numbers behind both plots.

In class_work, open both PNGs and their corresponding plot-value CSVs. For scene_01 the prefixes are scene_01_diffusion and scene_01_clusters. Reopen the results MAT file and check that the response count matches your audit. In your work log, record the source scene or thread, what one line represents, the ordering rule, the input pair and one observation from a curve. For a fresh trial, prepare its list in Step 5 and generate its matrix in Step 6. For a previously prepared pair, resume at Step 7.

~~~matlab
save(base + "_results.mat", ...
    'words', 'S', 'lags', 'similarity', ...
    'scales', 'rate', 'peakWeights', ...
    'intervalWeights', 'audit')
writetable(table(lags', similarity', ...
    'VariableNames', {'lag','similarity'}), ...
    base + "_diffusion.csv")
writetable(table(scales', rate', ...
    'VariableNames', {'scale','cluster_rate'}), ...
    base + "_clusters.csv")
R = load(base + "_results.mat", 'words');
disp(numel(R.words))
~~~

Checkpoint: I reopened my results, checked both plots and their values, and recorded one observation.

## Troubleshooting

A repository 404 calls for checking the signed-in GitHub account and collaborator access. Small text pointer files call for git lfs pull. Missing functions call for checking the repository working directory and MATLAB path. A matrix assertion calls for checking the exact list, dimensions, finite entries and minimum trial length. An unexpected curve calls for checking response order and boundaries. A square matrix alone cannot establish sequence provenance.
