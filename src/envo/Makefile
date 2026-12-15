# ----------------------------------------
# Makefile for envo
# Generated using ontology-starter-kit
# ODK Version: "Unknown"
# ----------------------------------------
# <do not edit above this line>
#
# This Makefile is for use by the ENVO Release Manager (currently cjm)
# Also used for the checks GitHub Actions runs, see .github/workflows/qc.yml
#
# See README-editors.md for more details on release process
# To make a release, type 'make release' in this directory

# ----------------------------------------
# Standard Constants
# ----------------------------------------
# these can be overwritten on the command line

OBO=http://purl.obolibrary.org/obo
URIBASE=                    $(OBO)
ONT=                        envo
ONTBASE=                    $(URIBASE)/$(ONT)
EDIT_FORMAT=                owl
PRE_SRC =                   $(ONT)-edit.$(EDIT_FORMAT)
SRC =                       $(ONT)-edit-module-merged.owl
CATALOG=                    catalog-v001.xml
USECAT=                     --catalog-xml $(CATALOG)
ROBOT=                      robot --catalog $(CATALOG)
OWLTOOLS=                   owltools
RELEASEDIR=                 ../..
REPORTDIR=                  reports
TMPDIR=                     tmp
SPARQLDIR =                 sparql
REPORT_FAIL_ON =            ERROR
OBO_FORMAT_OPTIONS =        
###SPARQL_VALIDATION_CHECKS =  equivalent-classes trailing-whitespace owldef-self-reference xref-syntax nolabels
SPARQL_VALIDATION_CHECKS =  equivalent-classes trailing-whitespace owldef-self-reference nolabels boolean-property-value
SPARQL_EXPORTS =            basic-report class-count-by-prefix edges xrefs obsoletes synonyms
ODK_VERSION =               "Unknown"

TODAY ?= $(shell date +%Y-%m-%d)
OBODATE ?= $(shell date +'%d:%m:%Y %H:%M')
VERSIONINFO ?= $(TODAY)

FORMATS = owl obo json
FORMATS_INCL_TSV = $(sort $(FORMATS) tsv)


# ----------------------------------------
# Top-level targets
# ----------------------------------------

.PHONY: .FORCE
all: all_imports all_main all_subsets sparql_test all_reports all_assets

# complete tests
test: all_modules all_imports envo.owl all_reports validate-dl-profile

# a more limited set of tests that can be run using github actions
continuous_integration_test: test_python all_reports envo.owl validate-dl-profile

full_test: test envo.check-obo subsets/EnvO-Lite-GSC.check-obo

# prints the Python version in the CI log
test_python:
	python3 --version

# TODO: add this back to tests
# validates the DL profile for envo-edit merged with RO.
# Note that it's necessary to merge the ontology first;
#       see https://github.com/ontodev/robot/issues/1040
validate-dl-profile: $(PRE_SRC)
	$(ROBOT) merge -i $< -I http://purl.obolibrary.org/obo/ro.owl convert -f ofn -o $(TMPDIR)/validate.ofn
	$(ROBOT) validate-profile --profile DL -i $(TMPDIR)/validate.ofn

test: validate-dl-profile

## -- main targets --
##
## By default this is the cross-product of {ont, ont-base} x FORMATS

MAIN_PRODUCTS = $(sort $(foreach r,$(RELEASE_ARTEFACTS), $(ONT)-$(r)) $(ONT))
MAIN_GZIPPED = 
MAIN_FILES = $(foreach n,$(MAIN_PRODUCTS), $(foreach f,$(FORMATS), $(n).$(f))) $(MAIN_GZIPPED)

all_main: $(MAIN_FILES)

# release products
#build: base all_modules all_imports envo.owl envo.obo envo.json subsets/envo-basic.obo subsets/envo-basic.json subsets/EnvO-Lite-GSC.obo

release: all copy-release

# stages release in top level folder
copy-release:
	rm -rf $(RELEASEDIR)/imports
	cp -pr catalog-v001.xml envo.obo envo.owl envo.json envo-base.owl subsets mappings imports $(RELEASEDIR)

base: envo-base.owl

# generic conversion to make obographjson from OWL files
%.json: %.owl
	$(ROBOT) convert -input $< -o $@

# consider replacing with robot reason -D
debug.owl: envo-edit.owl
	$(OWLTOOLS) --use-catalog  $< --merge-support-ontologies --run-reasoner -r elk -u -m $@

# currently fails
obo-check: envo-edit.owl
	$(OWLTOOLS) --use-catalog  $< -o -f obo $@.tmp && $(OWLTOOLS) --use-catalog  $@.tmp -o -f obo $@

MODS = entity_attribute_location entity_quality_location entity_attribute process_attribute chemical_concentration
ALL_MODS_OWL = $(patsubst %, modules/%.owl, $(MODS))
ALL_MODS_CSV = $(patsubst %, modules/%.csv, $(MODS))

# Merge in all module files, whilst removing the corresponding import
$(SRC): $(PRE_SRC)
	$(OWLTOOLS) $(USECAT) $<  $(patsubst %, --remove-import-declaration $(OBO)/envo/modules/%.owl, $(MODS)) -o $@.tmp
	$(OWLTOOLS) $(USECAT) $@.tmp  $(ALL_MODS_OWL) --merge-support-ontologies -o $@

# ----------------------------------------
# Export formats
# ----------------------------------------


$(ONT)-full.obo: $(ONT)-full.owl
	$(ROBOT) convert --input $< --check false -f obo $(OBO_FORMAT_OPTIONS) -o $@.tmp.obo && grep -v ^owl-axioms $@.tmp.obo > $@ && rm $@.tmp.obo
$(ONT)-full.json: $(ONT)-full.owl
	$(ROBOT) annotate --input $< --ontology-iri $(ONTBASE)/$@ --version-iri $(ONTBASE)/releases/$(TODAY)/$@  -a owl:versionInfo $(TODAY) \
		convert --check false -f json -o $@.tmp.json && mv $@.tmp.json $@
$(ONT)-base.obo: $(ONT)-base.owl
	$(ROBOT) convert --input $< --check false -f obo $(OBO_FORMAT_OPTIONS) -o $@.tmp.obo && grep -v ^owl-axioms $@.tmp.obo > $@ && rm $@.tmp.obo
$(ONT)-base.json: $(ONT)-base.owl
	$(ROBOT) annotate --input $< --ontology-iri $(ONTBASE)/$@ --version-iri $(ONTBASE)/releases/$(TODAY)/$@  -a owl:versionInfo $(TODAY) \
		convert --check false -f json -o $@.tmp.json && mv $@.tmp.json $@
# Main release artefacts
$(ONT).owl: $(ONT)-full.owl
	$(ROBOT) annotate --input $< --ontology-iri $(URIBASE)/$@ --version-iri $(ONTBASE)/releases/$(TODAY)/$@  -a owl:versionInfo $(TODAY) \
		convert -o $@.tmp.owl && mv $@.tmp.owl $@

$(ONT).obo: $(ONT).owl
	$(ROBOT) convert --input $< --check false -f obo $(OBO_FORMAT_OPTIONS) -o $@.tmp.obo && grep -v ^owl-axioms $@.tmp.obo > $@ && rm $@.tmp.obo
$(ONT).json: $(ONT)-full.owl
	$(ROBOT) annotate --input $< --ontology-iri $(URIBASE)/$@ --version-iri $(ONTBASE)/releases/$(TODAY)/$@  -a owl:versionInfo $(TODAY) \
		convert --check false -f json -o $@.tmp.json && mv $@.tmp.json $@

# ----------------------------------------
# Initiating Step: Reason over source
# ----------------------------------------


# by default we use ELK to perform a reason-relax-reduce chain
# after that we annotate the ontology with the release versionInfo

OTHER_SRC =


$(ONTOLOGYTERMS): $(SRC) $(OTHER_SRC)
	touch $(ONTOLOGYTERMS) && \
	$(ROBOT) query --use-graphs true -f csv -i $< --query ../sparql/envo_terms.sparql $@


# Subclass axioms ENVO asserts on other ontologies' classes (see the query).
INJECTED_AXIOMS =           $(TMPDIR)/$(ONT)-injected-axioms.ttl

$(INJECTED_AXIOMS): $(SRC)
	mkdir -p $(TMPDIR)
	$(ROBOT) remove --input $< --select imports \
		query --query $(SPARQLDIR)/injected-subclass-axioms.sparql $@

# base: A version of the ontology that does not include any externally imported axioms.
# Imports are resolved through the catalog, so the import files are not prerequisites
# (listing them would make every base build refresh the mirrors).
$(ONT)-base.owl: $(SRC) $(INJECTED_AXIOMS) $(OTHER_SRC)
	$(ROBOT) merge --input $< \
		reason --reasoner ELK --equivalent-classes-allowed asserted-only --exclude-tautologies structural --annotate-inferred-axioms false \
		relax \
		reduce -r ELK \
		remove --base-iri http://purl.obolibrary.org/obo/ENVO_ --base-iri http://purl.obolibrary.org/obo/envo# --axioms external --preserve-structure false --trim false \
		merge --input $(INJECTED_AXIOMS) \
		annotate --link-annotation http://purl.org/dc/elements/1.1/type http://purl.obolibrary.org/obo/IAO_8000001 \
			--ontology-iri $(ONTBASE)/$@ --version-iri $(ONTBASE)/releases/$(TODAY)/$@ -a owl:versionInfo $(TODAY) \
			--output $@.tmp.owl && mv $@.tmp.owl $@

# Full: The full artefacts with imports merged, reasoned
$(ONT)-full.owl: $(SRC) $(OTHER_SRC)
	$(ROBOT) merge --input $< \
		reason --reasoner ELK --equivalent-classes-allowed asserted-only --exclude-tautologies structural \
		relax \
		materialize --term BFO:0000050 \
		reduce -r ELK \
		annotate --ontology-iri $(ONTBASE)/$@ --version-iri $(ONTBASE)/releases/$(TODAY)/$@  -a owl:versionInfo $(TODAY)\
                --output $@.tmp.owl && mv $@.tmp.owl $@

###	ontology-release-runner --catalog-xml catalog-v001.xml --reasoner elk  --skip-format owx --skip-format obo  --error-report envo-errors.txt $< --allow-overwrite --asserted --simple
##	ontology-release-runner --catalog-xml catalog-v001.xml  --skip-format owx --run-obo-basic-dag-check --error-report envo-errors.txt $< --allow-overwrite --asserted --simple

#envo.owl: envo-edit.owl
#	$(ROBOT) reason -s true --input $< --reasoner elk --output $@

# ----------------------------------------
# Subsets
# ----------------------------------------

## -- subset targets --
##
## By default this is the cross-product of SUBSETS x FORMATS
## Note we also include TSV as a format


SUBSETS = envo-basic EnvO-Lite-GSC envoEmpo envoAstro envoPolar envoEmpo envoOmics envoCesab environmental_hazards \
   biome-hierarchy astronomical-body-part-hierarchy material-hierarchy process-hierarchy envoPlastics envoANZSoil

SUBSET_ROOTS = $(patsubst %, subsets/%, $(SUBSETS))
SUBSET_FILES = $(foreach n,$(SUBSET_ROOTS), $(foreach f,$(FORMATS_INCL_TSV), $(n).$(f)))


all_subsets: $(SUBSET_FILES)

subsets/%.tsv: subsets/%.owl
	$(ROBOT) export -i $< -c "ID|label|subClassOf [ID]|subClassOf [LABEL]|SYNONYMS|inSubset|definition" -e $@
#	$(ROBOT) query -f tsv -i $< -s ./sparql/labels.sparql $@

envo-simple.owl: envo-base.owl
	$(OWLTOOLS) --use-catalog $< --remove-imports-declarations --remove-dangling-annotations -o $@

# TODO - fix IRI
subsets/envo-basic.owl: envo-simple.owl
	$(OWLTOOLS) $< imports/ro_import.owl --merge-imports-closure --set-ontology-id $(OBO)/$@ -o $@.tmp && mv $@.tmp $@

subsets/envo-basic.obo: envo-simple.owl
	$(OWLTOOLS) $< imports/ro_import.owl --merge-imports-closure  --add-obo-shorthand-to-properties --set-ontology-id $(OBO)/$@ -o -f obo --no-check $@.tmp && grep -v ^owl-axioms $@.tmp > $@

#envo-mireot.obo: envo-edit.owl chebi-lite.obo pato-lite.obo
#	ontology-release-runner --no-subsets --skip-format owx --run-obo-basic-dag-check --no-reasoner --allow-overwrite --asserted --outdir build $< chebi-lite.obo pato-lite.obo && cp build/envo-merged.obo $@

#chebi-lite.obo:
#	$(OWLTOOLS) $(OBO)/chebi.obo --make-subset-by-properties -o -f obo $@
#pato-lite.obo:
#	$(OWLTOOLS) $(OBO)/pato.obo --make-subset-by-properties -o -f obo $@

subsets/biome-hierarchy.owl: envo.owl
	robot filter --input $< \
	  --term ENVO:00000428  \
	  --term IAO:0000115  \
	  --select "annotations self descendants" \
	  --signature true \
	annotate --ontology-iri $(ONTBASE)/$@ \
	  --version-iri $(ONTBASE)/releases/$(TODAY)/$@ \
	  -a owl:versionInfo "$@ $(TODAY)" \
	  --output $@
.PRECIOUS: subsets/biome-hierarchy.owl

subsets/astronomical-body-part-hierarchy.owl: envo.owl
	robot filter --input $< \
	  --term ENVO:01000813  \
	  --term IAO:0000115  \
	  --select "annotations self descendants" \
	  --signature true \
	annotate --ontology-iri $(ONTBASE)/$@ \
	  --version-iri $(ONTBASE)/releases/$(TODAY)/$@ \
	  -a owl:versionInfo "$@ $(TODAY)" \
	  --output $@
.PRECIOUS: subsets/astronomical-body-part-hierarchy.owl

subsets/material-hierarchy.owl: envo.owl
	robot filter --input $< \
	  --term ENVO:00010483  \
	  --term IAO:0000115  \
	  --select "annotations self descendants" \
	  --signature true \
	annotate --ontology-iri $(ONTBASE)/$@ \
	  --version-iri $(ONTBASE)/releases/$(TODAY)/$@ \
	  -a owl:versionInfo "$@ $(TODAY)" \
	  --output $@
.PRECIOUS: subsets/material-hierarchy.owl

subsets/process-hierarchy.owl: envo.owl
	robot filter --input $< \
	  --term ENVO:02500000  \
	  --term IAO:0000115  \
	  --select "annotations self descendants" \
	  --signature true \
	annotate --ontology-iri $(ONTBASE)/$@ \
	  --version-iri $(ONTBASE)/releases/$(TODAY)/$@ \
	  -a owl:versionInfo "$@ $(TODAY)" \
	  --output $@
.PRECIOUS: subsets/process-hierarchy.owl

release-diffs:
	cd diffs && make


## -- import targets --
##
## By default this is the cross-product of IMPORT_MODULES x FORMATS

IMPORTS = pato uberon chebi ro pco foodon go ncbitaxon  obi po iao fao

IMPORT_ROOTS = $(patsubst %, imports/%_import, $(IMPORTS))
IMPORT_OWL_FILES = $(foreach n,$(IMPORT_ROOTS), $(n).owl)
IMPORT_FILES = $(IMPORT_OWL_FILES)

# this adds IMPORT_FILES as a dependency; the recipe is below
all_imports: $(IMPORT_FILES)


# ----------------------------------------
# Regenerate imports
# ----------------------------------------
# Uses OWLAPI Module Extraction code

# Type 'make imports/X_import.owl' whenever you wish to refresh the import for an ontology X. This is when:
#
#  1. X has changed and we want to include these changes
#  2. We have added one or more new IRIs from X into envo-edit.owl
#  3. We have removed references to one or more IRIs in X from envo-edit.owl
#
# You should NOT edit these files directly, changes will be overwritten.
#
# If you want to add something to these, edit envo-edit.owl and add an axiom with a IRI from X. You don't need to add any information about X.

# Base URI for local subset imports
ENVO_IMPORTS_BASE_URI = $(OBO)/envo

# owltools command for removing self-reference
# this is a temp fix until all upstreams implement Jim's solution
# See also https://github.com/EnvironmentOntology/envo/issues/610
REMOVE_SELF_REF= --remove-classes-in-idspace -d ENVO


# Make this target to regenerate ALL
all_imports: $(patsubst %, imports/%_import.owl,$(IMPORTS)) $(patsubst %, imports/%_import.obo,$(IMPORTS))

SEEDS= $(patsubst %, imports/%_terms.txt,$(IMPORTS))

KEEPRELS = BFO:0000050 BFO:0000051 RO:0002202 immediate_transformation_of RO:0002176 IAO:0000136

# See https://github.com/EnvironmentOntology/envo/issues/521
imports/seed.txt: $(SRC)
	$(ROBOT) query -f csv -i $< --query ./sparql/terms.sparql $@.tmp &&\
	cat $@.tmp | sort | uniq >  $@
#imports/seed.tsv: envo-edit.owl $(ALL_MODS_OWL)
#	$(OWLTOOLS) $(USECAT) $< --merge-imports-closure --export-table $@.tmp && cut -f1 $@.tmp | grep purl.obolib | sort -u > $@

imports/%_combined_seed.tsv: imports/%_terms.txt imports/seed.txt
	cut -f1 $^ | sort -u > $@

# Create an import module using the OWLAPI module extraction code via OWLTools.
# We use the standard catalog, but rewrite the import to X to be a local mirror of ALL of X.
# After extraction, we further reduce the ontology by creating a "mingraph" (removes all annotations except label) and by
imports/%_import.owl: mirror/%.owl envo-edit.owl imports/%_combined_seed.tsv
	$(ROBOT) extract -i $< -T imports/$*_combined_seed.tsv -m BOT -O $(ENVO_IMPORTS_BASE_URI)/$@ \
		remove --select "<http://purl.obolibrary.org/obo/CL_*>" remove --select "<http://purl.obolibrary.org/obo/CARO_*>"  -o $@.tmp.owl && mv $@.tmp.owl $@

imports/%_import.obo: imports/%_import.owl
	$(OWLTOOLS) $(USECAT) $< -o -f obo --no-check $@


# --remove-classes-in-idspace ENVO

# clone remote ontology locally, perfoming some excision of relations and annotations
mirror/%-local.owl:
	wget --no-check-certificate $(OBO)/$*.owl -O $@
.PRECIOUS: mirror/%-local.owl

mirror/%.owl: mirror/%-local.owl
	$(OWLTOOLS) $< --remove-annotation-assertions -l --remove-dangling-annotations --make-subset-by-properties -f $(KEEPRELS)  -o $@
.PRECIOUS: mirror/%.owl

mirror/obi.owl: envo-edit.owl
	$(OWLTOOLS) $(OBO)/obi.owl --remove-classes-in-idspace GO --remove-classes-in-idspace ENVO --remove-classes-in-idspace CHEBI --remove-classes-in-idspace UBERON --remove-annotation-assertions -l -s -d --remove-axiom-annotations --remove-dangling-annotations --make-subset-by-properties -f $(KEEPRELS) --set-ontology-id $(OBO)/obi.owl -o $@
.PRECIOUS: mirror/%.owl

CHEBI_MIRROR=http://purl.obolibrary.org/obo/upheno/chebi_slim.owl
# chebi.owl is large. Using OBO Chebi Slim instead (https://github.com/obophenotype/chebi_obo_slim)
mirror/chebi-local.owl: 
	wget --no-check-certificate $(CHEBI_MIRROR) -O $@ && touch $@
mirror/chebi.owl: mirror/chebi-local.owl
	$(OWLTOOLS) --no-debug $< --log-debug --remove-annotation-assertions -l --remove-dangling-annotations --make-subset-by-properties -f $(KEEPRELS)  -o $@
.PRECIOUS: mirror/%.owl

mirror/foodon.owl: 
	$(ROBOT) merge -I $(OBO)/foodon.owl \
	 remove --base-iri FOODON --axioms external \
	  relax reduce \
	  -o $@.tmp.owl && \
	$(OWLTOOLS) $@.tmp.owl --make-subset-by-properties -f $(KEEPRELS) -o $@
.PRECIOUS: mirror/%.owl

mirror/po.owl: envo-edit.owl
	$(ROBOT) merge -I $(OBO)/po.owl \
	 remove --base-iri PO --axioms external \
	  relax reduce \
	  -o $@
.PRECIOUS: mirror/po.owl

mirror/ro.owl:
# this removes the property chains from the ro import; use ro-base instead
#	$(ROBOT) merge -I $(OBO)/ro.owl remove --base-iri RO --base-iri BFO --axioms external -o $@
	$(ROBOT) merge -I $(OBO)/ro/ro-base.owl -o $@
.PRECIOUS: mirror/ro.owl

mirror/bfo.owl: envo-edit.owl
	$(OWLTOOLS) $(OBO)/bfo.owl --merge-imports-closure --make-subset-by-properties -f // --remove-external-classes BFO --remove-annotation-assertions -l -s -d  --remove-dangling --set-ontology-id $(OBO)/bfo.owl -o $@
.PRECIOUS: mirror/%.owl

# UBERON is downloaded before owltools reads it because the OWLAPI version inside
# owltools does not follow the PURL redirect and tries to parse the error page.
# See https://github.com/EnvironmentOntology/envo/pull/1289
# The OBO format predates that fix. Mirroring uberon-base.owl with ROBOT, as ODK
# does, would remove the need for both owltools and the OBO file here.
mirror/uberon.owl: 
	mkdir -p $(TMPDIR) && wget http://purl.obolibrary.org/obo/uberon.obo -O $(TMPDIR)/uberon.obo
	$(OWLTOOLS) $(TMPDIR)/uberon.obo  --remove-axiom-annotations  --make-subset-by-properties -f $(KEEPRELS) --remove-external-classes UBERON --remove-dangling-annotations --remove-annotation-assertions -l -s -d --set-ontology-id $(OBO)/uberon.owl -o $@
.PRECIOUS: mirror/%.owl


mirror/fao.owl: envo-edit.owl
	$(OWLTOOLS) $(OBO)/fao.owl --remove-annotation-assertions -l -s -d --remove-axiom-annotations --remove-dangling-annotations --make-subset-by-properties -f $(KEEPRELS) --set-ontology-id $(OBO)/fao.owl -o $@
.PRECIOUS: mirror/%.owl

mirror/ncbitaxon.owl:
	wget http://purl.obolibrary.org/obo/ncbitaxon/subsets/taxslim.owl -O $@.tmp
	OWLTOOLS_MEMORY=16G $(OWLTOOLS) $@.tmp --remove-annotation-assertions -l -s -d --remove-axiom-annotations --remove-dangling-annotations  --set-ontology-id $(OBO)/ncbitaxon.owl -o $@
	rm $@.tmp
.PRECIOUS: mirror/ncbitaxon.owl

# PCO woes:
#
# it's necessary to reason first with PCO. See: https://github.com/PopulationAndCommunityOntology/pco/issues/83
#
#
# need to strip additional https class:
# https://github.com/PopulationAndCommunityOntology/pco/issues/85
#
# https://github.com/ontodev/robot/issues/693
mirror/pco.owl: envo-edit.owl
	$(ROBOT) reason -r HERMIT -I $(OBO)/pco.owl relax \
	 remove --base-iri PCO --axioms external \
	 remove --term https://purl.obolibrary.org/obo/PCO_0000044 -o $@.tmp.owl && \
	$(OWLTOOLS) $@.tmp.owl --make-subset-by-properties -f $(KEEPRELS) -o $@
.PRECIOUS: mirror/%.owl

mirror/iao.owl: envo-edit.owl
	$(OWLTOOLS) $(OBO)/iao.owl --remove-annotation-assertions -l -s -d --remove-axiom-annotations --remove-dangling-annotations --make-subset-by-properties -f $(KEEPRELS) --set-ontology-id $(OBO)/iao.owl -o $@
.PRECIOUS: mirror/%.owl

mirror/pato.owl: envo-edit.owl
	$(OWLTOOLS) $(OBO)/pato.owl --remove-annotation-assertions -l -s -d --remove-axiom-annotations --remove-dangling-annotations --make-subset-by-properties -f $(KEEPRELS) --set-ontology-id $(OBO)/pato.owl -o $@
.PRECIOUS: mirror/%.owl

# ----------------------------------------
# ALL ASSETS
# ----------------------------------------
## -- all files/assets --

ASSETS = \
  $(IMPORT_FILES) \
  $(MAIN_FILES) \
  $(REPORT_FILES) \
  $(SUBSET_FILES)

.PHONY: all_assets
all_assets: $(ASSETS) check_rdfxml_assets

show_assets:
	echo $(ASSETS)
	du -sh $(ASSETS)

check_rdfxml_%: %
	@check-rdfxml  $<

.PHONY: check_rdfxml_assets
check_rdfxml_assets: $(foreach product,$(MAIN_PRODUCTS),check_rdfxml_$(product).owl)

# ----------------------------------------
# STYLE CHECKS
# ----------------------------------------
is_utf: envo-edit.owl
	iconv -f UTF-8 -t ISO-8859-15 $< > $@

# ----------------------------------------
# OBO CHECKS
# ----------------------------------------

DISABLE= multiply-labeled-edge valid-id-space isa-incomplete ascii-check has-definition bad-pmid ontology-declaration-check referenced-id-syntax-check owl-axiom-check
%.obo-gocheck: %.obo GO.xrf_abbs
	iconv -f UTF-8 -t ISO-8859-15 $< > $@-iconv && \
	check-obo-for-standard-release.pl --xref-abbs GO.xrf_abbs $(patsubst %,--disable-%,$(DISABLE)) $< > $@.tmp && mv $@.tmp $@

GO.xrf_abbs: envo-edit.owl
	wget http://geneontology.org/doc/GO.xrf_abbs -O $@ && touch $@

# ----------------------------------------
# SLIMS
# ----------------------------------------
# These all depend on envo-basic, which is the whole ontology (ie all classes), minus non-basic axioms (e.g. complex owl axioms, some relations)

# Update to use full ENVO graph, as other ontology terms may be included


subsets/%.owl: subsets/envo-basic.obo
	$(OWLTOOLS) $< --extract-ontology-subset --fill-gaps --subset $* -o $@.tmp && \
	$(ROBOT) annotate -i $@.tmp --ontology-iri $(ONTBASE)/$@ --version-iri $(ONTBASE)/releases/$(TODAY)/$@  -a owl:versionInfo $(TODAY) \
	  --output $@
.PRECIOUS: subsets/%.owl
subsets/%.obo: subsets/%.owl
	$(OWLTOOLS) $< -o -f obo --no-check $@.tmp && grep -v ^owl-axioms: $@.tmp > $@



# ----------------------------------------
# Reports
# ----------------------------------------
REPORTS=edges basicReport termTable tags stats subsetTable
all_reports: $(patsubst %, reports/envo-%.tsv, $(REPORTS)) all_robot_reports

reports/envo-%.tsv: envo.owl sparql/%.sparql
	robot query -f tsv -i $< -q  sparql/$*.sparql $@.tmp && mv $@.tmp $@

# ----------------------------------------
# Sparql queries: Q/C
# ----------------------------------------

# these live in the ../sparql directory, and have suffix -violation.sparql
# adding the name here will make the violation check live.
# NOTE: these will soon be phased out and replaced by robot-report

#  run all violation checks
SPARQL_VALIDATION_QUERIES = $(foreach V,$(SPARQL_VALIDATION_CHECKS),$(SPARQLDIR)/$V-violation.sparql)
sparql_test: $(SRC)
	$(ROBOT) verify  --catalog catalog-v001.xml -i $< --queries $(SPARQL_VALIDATION_QUERIES) -O reports/

# ENVO IDs must never be lost: fails if a term labelled in ENVO's own sources
# at ID_CHECK_BASE (src/envo of another checkout, e.g. the PR base) has no
# label here. Run in CI on every pull request.
ID_CHECK_BASE ?=
.PHONY: check-lost-ids
check-lost-ids:
	@test -n "$(ID_CHECK_BASE)" || (echo "Set ID_CHECK_BASE to the src/envo directory of the base revision" && exit 1)
	bash util/check-lost-ids.sh $(ID_CHECK_BASE) . $(PRE_SRC) $(ALL_MODS_OWL) $(OTHER_SRC)

# ----------------------------------------
# ROBOT report
# ----------------------------------------
all_robot_reports: reports/envo-edit-robot-report.tsv reports/envo-base-robot-report.tsv reports/envo-src-robot-report.tsv

# we use a modified profile that allows missing labels, as we sometimes declare properties on
# an auto-class from modules (e.g ENVO:09200020)
reports/envo-edit-robot-report.tsv: $(PRE_SRC)
	$(ROBOT) report -p reports/report_profile_edit.txt -l true -i $< --fail-on ERROR --print 5 -o $@

# default profile. --base-iri limits the report to ENVO's own terms, as ODK does by
# default, because terms from imports get false missing_label errors in files that
# leave the imports out.
reports/envo-src-robot-report.tsv: $(SRC)
	$(ROBOT) report -l true -i $< --base-iri http://purl.obolibrary.org/obo/ENVO_ --base-iri http://purl.obolibrary.org/obo/envo --fail-on $(REPORT_FAIL_ON) --print 5 -o $@

# default profile, limited to ENVO's own terms as above
reports/envo-base-robot-report.tsv: envo-base.owl
	$(ROBOT) report -l true -i $< --base-iri http://purl.obolibrary.org/obo/ENVO_ --base-iri http://purl.obolibrary.org/obo/envo --fail-on $(REPORT_FAIL_ON) --print 5 -o $@


# ----------------------------------------
# Temp
# ----------------------------------------
mappings/gold-mapping.txt: envo.owl
	blip-findall -u metadata_nlp_parent_dist2_hook -r obol_av -i sources/gold.obo -i $< -u metadata_nlp -goal index_entity_pair_label_match "entity_pair_label_reciprocal_best_intermatch(X,Y,S)" -use_tabs -label -no_pred > $@.tmp && cut -f1-4 $@.tmp | sort -u > $@



# ----------------------------------------
# Modules (from envo-p)
# ----------------------------------------


all_modules: all_modules_owl all_modules_obo
all_modules_owl: $(ALL_MODS_OWL)
all_modules_obo: $(patsubst %, modules/%.obo, $(MODS))

modules/%.owl: modules/%.csv patterns/%.yaml curie_map.yaml 
	@perl -pe 's/\r\n/\n/' $< > $<.tmp && mv $<.tmp $< # replace crlf with lf
	if [ true = true ]; then dosdp-tools generate --table-format=csv --template=./patterns/$*.yaml --outfile=modules/$*.tmp.owl --obo-prefixes=true --infile=modules/$*.csv; fi
	$(ROBOT) annotate --input modules/$*.tmp.owl -O http://purl.obolibrary.org/obo/envo/modules/$*.owl --output modules/$*.owl && rm modules/$*.tmp.owl

modules/%.obo: modules/%.owl
	$(OWLTOOLS) $< -o -f obo $@.tmp && grep -v ^owl-axioms $@.tmp > $@

modules/ebi_biomes.owl: modules/ebi_biomes.csv
	$(ROBOT) template --template $< -i imports/ro_import.owl -o $@.tmp.owl && mv $@.tmp.owl $@


envo-edit.csv: envo-edit.owl
	$(OWLTOOLS) $(USECAT) $< --merge-support-ontologies --export-table $@.tmp && cut -f1 $@.tmp | grep ENVO_ | perl -npe 's@https@http@' > $@

fill: envo-edit.csv
	fill-col1-ids.pl --min 9000000 -m 10000000  $(ALL_MODS_CSV) $<

# meta

# Empty mirror/ and tmp/ so the next build fetches every mirror again, not only
# the ones whose rules depend on envo-edit.owl. Run before a release.
# mirror/.gitignore and mirror/README.md are tracked, so only *.owl is removed there.
.PHONY: clean
clean:
	rm -f ./mirror/*.owl
	rm -rf ./tmp/*

#modules/%.tsv:
#	blip-findall -i patterns/spec.obo  -consult pmaker.pro -r envo -r chebi -r pato pattern_$*/3 -no_pred -label -use_tabs > $@

include envo.Makefile